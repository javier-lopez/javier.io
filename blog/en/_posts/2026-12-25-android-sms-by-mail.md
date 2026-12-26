---
layout: post
title: "android-sms-by-mail, forward sms"
tags: [android, tools]
description: "Some apps charge up to $19.95 a month to forward SMS to email, which is a broadcast receiver and one SMTP conversation. The code, what it takes to make it reliable, and a free app that does it..."
image: /assets/img/android-sms-by-mail-card.png
related:
  - /blog/en/2026/12/06/android-adb-lazarus.html
  - /blog/en/2026/10/27/cmdfound.html
---

## {{ page.title }}

###### {{ page.date | date_to_string }}

Paying every month to get your own SMS in your own mail is absurd. It is a text
of 160 characters that goes from a phone you own to a mailbox you own. Some
apps charge up to $19.95 a month. Anyone with an LLM can build this in a couple
of hours.

### The code

Android tells every app that has the `RECEIVE_SMS` permission when a message
arrives, and starts the app if it was not running
([`SMS_RECEIVED`](https://developer.android.com/reference/android/provider/Telephony.Sms.Intents#SMS_RECEIVED_ACTION)
is one of the few broadcasts that
[still do that](https://developer.android.com/develop/background-work/background-tasks/broadcasts/broadcast-exceptions)).
The receiver puts the parts of the message together and sends them:

    public class SmsReceiver extends BroadcastReceiver {
        @Override public void onReceive(Context context, Intent intent) {
            StringBuilder sms = new StringBuilder();
            for (SmsMessage part : Telephony.Sms.Intents.getMessagesFromIntent(intent)) {
                if (sms.length() == 0) sms.append(part.getOriginatingAddress()).append("\n\n");
                sms.append(part.getMessageBody());
            }
            PendingResult result = goAsync();
            new Thread(() -> {
                try { Mail.send(sms.toString()); }
                catch (IOException e) { Log.e("sms", "not sent", e); }
                finally { result.finish(); }
            }).start();
        }
    }

Sending needs no library either. SMTP is from 1982, and it is a conversation
in plain text inside a TLS socket. `say` writes a line and throws an exception
if the answer does not start with that code:

    static void send(String sms) throws IOException {
        SSLSocketFactory tls = (SSLSocketFactory) SSLSocketFactory.getDefault();
        try (SSLSocket s = (SSLSocket) tls.createSocket(HOST, 465)) {
            SSLParameters p = s.getSSLParameters();
            p.setEndpointIdentificationAlgorithm("HTTPS"); // check the name too
            s.setSSLParameters(p);
            say(s, null, "220");
            say(s, "EHLO [127.0.0.1]", "250");
            say(s, "AUTH PLAIN " + base64("\0" + USER + "\0" + PASSWORD), "235");
            say(s, "MAIL FROM:<" + FROM + ">", "250");
            say(s, "RCPT TO:<" + TO + ">", "250");
            say(s, "DATA", "354");
            say(s, "From: " + FROM + "\r\nTo: " + TO + "\r\nSubject: SMS\r\n"
                    + "MIME-Version: 1.0\r\n"
                    + "Content-Type: text/plain; charset=UTF-8\r\n"
                    + "Content-Transfer-Encoding: base64\r\n\r\n"
                    + base64(sms).replaceAll(".{76}", "$0\r\n") + "\r\n.", "250");
        }
    }

With `say`, `base64`, the manifest and a screen that asks for the permission,
that is the app.

### The rest of the work

[android-sms-by-mail](https://github.com/nebulosa/android-sms-by-mail) took me
longer than a couple of hours. The code above works on a phone that is on,
unlocked and connected, from a vendor that lets apps run. Most of the time
went into the other cases:

- **No network.** Each SMS is written to disk before anything else, and tried
  again until the mail server takes it.
- **A reboot.** Android keeps the messages until somebody unlocks the phone.
  An option sends them before the PIN.
- **Vendors that stop apps.** MediaTek's DuraSpeed drops the broadcast instead
  of starting the app, whatever the battery settings say. So the app keeps a
  service running, comes back by itself, and compares the inbox with what it
  was told.
- **Two SIMs.** You choose which one is forwarded, and to whom. The other one
  stays in the phone, even if you swap the slots.

With all of that, the two methods became about 7,100 lines of Java, and 2,200
more of tests. The apk is about 160 KB, built without Gradle.

![android-sms-by-mail: the messages sent today, the SIM to forward, and the mail that arrives](/assets/img/android-sms-by-mail.webp)

There is no server of mine in between, no account, no ads and no analytics: the
phone talks to your mail server.

### Install

You need Android 14 or newer and a mail account that can send through SMTP.
Download the apk from the
[latest release](https://github.com/nebulosa/android-sms-by-mail/releases/latest),
open it and follow its five steps. It is not on Google Play, and Android
blocks the SMS permission for apps installed from a file until you allow it in
the app's settings; the
[README](https://github.com/nebulosa/android-sms-by-mail#install) says how.

That's it, happy hacking! &#128522;
