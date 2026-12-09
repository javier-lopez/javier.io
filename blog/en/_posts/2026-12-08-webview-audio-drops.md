---
layout: post
title: "android webview, sound that drops while a streaming app writes to disk"
tags: [android, linux]
description: "On an Android TV projector with modest hardware, a WebView app lost its sound for seconds at a time while it stored a film in Cache Storage. The cause was WebView's memory-mapped metrics file and the kernel's mmap lock, found with /proc sampling and off-CPU stacks without root..."
related:
  - /blog/en/2026/12/06/android-adb-lazarus.html
---

## {{ page.title }}

###### {{ page.date | date_to_string }}

My Android TV app is a WebView around a web player. The player plays HLS
through MSE, and while a film plays a service worker downloads the rest of it
into [Cache Storage](https://developer.mozilla.org/en-US/docs/Web/API/Cache)
at full speed. On a projector the sound went silent for seconds at a time
while that download ran, and often stayed silent until the player rebuilt the
media.

The cause was a file WebView maps into memory for its own metrics. Below is how
I found it, all from [adb](/blog/en/2026/12/06/android-adb-lazarus.html) and
without root, and the fix an app can apply today.

The projector, a JMGO N1 Ultra (model H93A):

- SoC MStar m7632, a 32-bit ARM kernel 5.15, 1.7 GB of RAM.
- eMMC storage, `/data` on ext4 with file-based encryption.
- Android 14, Android System WebView 158.0.8127.92.

### The logs

Every silence was
[AudioFlinger](https://source.android.com/docs/core/audio), Android's mixer,
taking the WebView's track off its list, with a slow frame from the app's own
process next to it:

    I AudioFlinger: BUFFER TIMEOUT: remove(83) from active list on thread 0xa895d900
    I OpenGLRenderer: Davey! duration=1296ms; Flags=0, ...

### Sampling /proc per thread

To see which thread stopped, I read the app's threads in `/proc` every 100 ms.
With a debuggable build, `run-as` gives a shell the app's own uid, which can
also read each thread's `io` file:

    $ adb shell run-as <package> sh -s < sample.sh

`sample.sh` runs in the device's mksh:

    P=$(pidof <package>)
    for d in /proc/$P/task/*; do
        read -r c < $d/comm; [ "$c" = AudioTrack ] && T=$d
    done
    while :; do
        read -r st < $T/stat; s=${st#*) }; set -- $s
        while read -r k v; do [ "$k" = write_bytes: ] && wb=$v; done < $T/io
        echo "$EPOCHREALTIME state=$1 minflt=$8 majflt=${10} write_bytes=$wb"
        sleep 0.1
    done

A second loop read `/proc/vmstat` at the same rate.

`AudioTrack` is the thread that runs WebView's
[AAudio](https://developer.android.com/ndk/guides/audio/aaudio/aaudio)
callback. Before every drop it sat in state D, uninterruptible sleep, for a
second or more, and only while the page was writing a film: 12 drops in
14 min 30 s of writing, none in the next 11 min 39 s once the film was whole
on the disk.

The same samples ruled out memory pressure: in 10 of 14 waits of 0.4 s or more
the system took no major fault and no swap-in, and nothing stalled in
allocation. They showed the disk standing still instead, `pgpgout` and
`nr_writeback` frozen right after 15 to 21 MB written in 2 s. The eMMC takes
about a second to answer a flush. During those waits the audio thread itself
took no fault and wrote no byte:

    0.50 S minflt=1342 majflt=1065 write_bytes=4317184
    0.60 D minflt=1342 majflt=1065 write_bytes=4317184
    ...
    1.18 D minflt=1342 majflt=1065 write_bytes=4317184
    1.28 S minflt=1342 majflt=1065 write_bytes=4317184

So it was waiting inside a system call, and 3 to 9 other threads of the
process waited with it.

### The double write

Over 9 min 44 s the process wrote 3 280 MB while Cache Storage grew by
1 477 MB. The worker fetched segments with
[`cache: "no-cache"`](https://developer.mozilla.org/en-US/docs/Web/API/Request/cache),
which revalidates but still stores the response in WebView's HTTP cache, so
every segment went to disk twice. The worker keeps the bytes itself:

    fetch(req, { cache: "no-store" })

That halves what the disk takes. It didn't stop the drops.

### Off-CPU stacks without root

[simpleperf](https://developer.android.com/ndk/guides/simpleperf)
([docs](https://android.googlesource.com/platform/system/extras/+/main/simpleperf/doc/README.md))
ships with Android and records a debuggable app without root.
`--trace-offcpu` also records the stack each thread was in when it left the
CPU, so a thread asleep for a second shows where it slept:

    $ adb shell simpleperf record --app <package> --trace-offcpu \
          --call-graph fp -e cpu-clock -f 20 --duration 150 \
          -o /data/local/tmp/perf.data
    $ adb shell simpleperf report-sample -i /data/local/tmp/perf.data \
          --show-callchain --include-thread-name > offcpu.txt

A short Python script pairs each thread's switch-out with its next switch-in
and lists the spans that overlap the audio thread's wait. The kernel hides its
symbols from the shell
([`kptr_restrict`](https://docs.kernel.org/admin-guide/sysctl/kernel.html#kptr-restrict)),
so kernel frames are bare addresses. Trimmed, innermost frame first:

    # threads off the CPU during a 0.77 s wait of AudioTrack
    ThreadPoolForeg off 0.85s c051d6da c051d4fa c049df8e ... c04170ba ...
                              c0119672 <libwebviewchromium.so+0x29ab866>
    ThreadPoolForeg off 0.87s c051d6da c051d4fa c049df8e ... <__openat>
    NetworkService  off 0.80s c10b064a c10b00ea c03801da <munmap>
    AudioTrack      off 0.77s c10aad2e c10aeace c036fd7e ... <syscall>
    mali-mem-purge  off 0.46s c10aad2e c10aeace c10b5d82 c0119672 <je_free>

Addresses can still be read by what they share across threads whose system
call you know:

- `c0119672` sits under user code that faulted: the page fault handler.
- `c10aad2e c10aeace` sit under a page fault: waiting for the mmap lock, which
  a fault takes for reading. `c10b064a c10b00ea` sit under `munmap`: waiting
  for it for writing.
- `c051d6da c051d4fa c049df8e` sit under an `openat` creating a file on
  `/data` and under the WebView fault: ext4 waiting to start a journal handle.
  Above it, the fault shares frames with a `pwrite64` updating a file's
  modification time.

A write fault that updates a file's time is a store into a shared file
mapping. The process had one on `/data`:

    no_backup/.webview/BrowserMetrics/BrowserMetrics-<time>-<pid>.pma

WebView keeps its UMA histograms there
([`aw_field_trials.cc`](https://chromium.googlesource.com/chromium/src/+/main/android_webview/browser/aw_field_trials.cc),
[`persistent_histograms.cc`](https://chromium.googlesource.com/chromium/src/+/main/components/metrics/persistent_histograms.cc)),
and every thread that records a histogram writes into it, the AAudio callback
included
([`aaudio_stream_wrapper.cc`](https://chromium.googlesource.com/chromium/src/+/main/media/audio/android/aaudio_stream_wrapper.cc)).
In the three long waits I recorded, a different thread was in that fault each
time, at the same instruction of `libwebviewchromium.so`.

### The lock

     ThreadPool     stores a histogram into the mapped .pma
                    └─► write fault, holds mmap_lock for READ
                        └─► ext4 waits for the journal ─── eMMC busy ~1 s
     NetworkService munmap ─► wants mmap_lock for WRITE, queues
     AudioTrack     futex  ─► wants mmap_lock for READ, queues behind
                              the writer
                    ... more than a second ...
     AudioFlinger   BUFFER TIMEOUT, track removed

Once a writer is queued on a rwsem, new readers queue behind it, so one
sleeping fault and one `munmap` stop every thread that needs the lock. The
audio thread needs it because its futex lives in memory shared with the mixer
process, and for a shared futex the kernel looks up the page behind it. Kernels
from 6.4 have per-VMA locks ([LWN](https://lwn.net/Articles/906852/)), which
let most faults avoid the process-wide lock; 5.15 doesn't.

### The fix

WebView has no switch for this.
[`MetricsOptOut`](https://developer.android.com/develop/ui/views/layout/webapps/managing-webview#metrics)
only changes the upload consent. `PersistentHistograms` isn't in WebView's
[production flag list](https://chromium.googlesource.com/chromium/src/+/refs/tags/158.0.8127.92/android_webview/java/src/org/chromium/android_webview/common/ProductionSupportedFlagList.java),
and a [flags file](https://chromium.googlesource.com/chromium/src/+/main/android_webview/docs/commandline-flags.md)
did nothing on this user build.

Chromium has a fallback: when it can't create the mapped file it keeps the
histograms in local memory, and that code hasn't changed since 2019. A plain
file where the `BrowserMetrics` folder goes makes the creation fail. WebView
deletes that file a few seconds after it starts
([`file_metrics_provider.cc`](https://chromium.googlesource.com/chromium/src/+/refs/tags/158.0.8127.92/components/metrics/file_metrics_provider.cc)),
so the app puts it back at every start, before anything starts Chromium in the
process (a WebView, `CookieManager`, `WebSettings.getDefaultUserAgent`). It
covers both folders WebView has used:

    override fun onCreate(saved: Bundle?) {
        super.onCreate(saved)
        val parents = listOf(
            File(noBackupFilesDir, ".webview"),  // WebView 151 and later
            getDir("webview", MODE_PRIVATE),     // WebView 150 and older
        )
        for (dir in parents) {
            val block = File(dir, "BrowserMetrics")
            dir.mkdirs()
            if (block.isDirectory) block.deleteRecursively()
            if (!block.isFile) block.createNewFile()
        }
        // ... then the WebView
    }

Fifteen seconds after starting, the app reads its own `/proc/self/maps` and
logs whether a `BrowserMetrics` `.pma` is mapped, so a WebView update that
moves the file again shows up in the log.

### Numbers

The same film playing, the download at full speed. "Driver" is the worker's
own fetch and `cache.put` loop, run inside the live service worker through
WebView's DevTools socket, so each variant gets the same load without a
rebuild.

| Load | Histograms | Disk MB/s | Written ÷ downloaded | Waits ≥ 0.4 s per 10 min | Longest wait | Drops per 10 min |
|---|---|---|---|---|---|---|
| Real download, 9 min 17 s | file | 5.63 | 2.22 | 5.4 | 1.87 s | 3.2 |
| Driver, one write, 5 min 42 s | file | 5.5 | 1.12 | 12.3 | 1.24 s | 5.3 |
| **Real download, 10 min 13 s** | **memory** | 6.74 | 2.02 | **0** | none | **0** |
| Driver, double write, 6 min | memory | 8.57 | 2.03 | 0 | 0.27 s | 0 |
| **Driver, one write, 6 min** | **memory** | 5.16 | 1.01 | **0** | none | **0** |

With the file mapped, other write patterns (puts one at a time, one OPFS file,
8 MB batches) still had long waits. With the histograms in memory the sound
held even at 8.57 MB/s, but the screen still stalled once there, so the app
keeps both changes. These are short runs on one device.

### Upstream

Nobody had reported this for WebView or Android:

- [issues.chromium.org/581090722](https://issues.chromium.org/issues/581090722),
  opened in November, is the desktop twin: Chromium on Linux and Btrfs, the
  main thread blocking up to 1.5 s in `btrfs_page_mkwrite` on the same `.pma`.
- [crbug 888028](https://issues.chromium.org/issues/40594923) asked in 2018 to
  measure the jank of file-backed histograms on slow disks. It was closed as
  obsolete without a measurement.
- Chrome on Android kept low-end devices on local memory from M71
  ([CL 1294293](https://chromium-review.googlesource.com/c/1294293)) until
  [CL 2725819](https://chromium-review.googlesource.com/c/chromium/src/+/2725819)
  removed the rule in March 2021. WebView switched to the mapped file the same
  day ([CL 2728516](https://chromium-review.googlesource.com/c/chromium/src/+/2728516))
  and never had that rule.

I filed it as
[issues.chromium.org/594962880](https://issues.chromium.org/issues/594962880),
under Mobile > WebView. It asks for local memory when the app sets
`MetricsOptOut`, a low-end exemption like Chrome's, or a supported switch for
embedders.

If you ship a WebView app for devices with eMMC and little RAM, grep your
process's `/proc/self/maps` for `BrowserMetrics`. If the `.pma` is there and the app
writes a lot to `/data`, any thread that needs the mmap lock can stall while
the disk flushes, the audio thread included.

That's it, happy hacking! &#128522;
