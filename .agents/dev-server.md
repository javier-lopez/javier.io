# Running the dev server

Ports start at 5000 (and 35729 for livereload) and go up to the first free one.
Compose cannot do that search itself: a published range (`"5000-5100:5000"`)
lets Docker pick a free host port, but the container still listens on its own,
and livereload needs both to match (see below). So the search is ours -- and the
only probe that can be trusted is the bind itself:

```bash
docker compose ps jekyll    # already up? use the port it shows, stop here
stop=
for p in $(seq 5000 5020); do
    if out=$(JEKYLL_PORT=$p JEKYLL_LIVERELOAD_PORT=$((p + 30729)) \
             docker compose up -d 2>&1); then
        echo "serving on http://127.0.0.1:$p"; stop=1; break
    fi
    case $out in
        *"already allocated"*|*"address already in use"*) continue ;;
        *) printf '%s\n' "$out" >&2; stop=1; break ;;
    esac
done
[ "$stop" ] || echo "nothing free in 5000-5020" >&2
```

Check `ps` first because a running stack holds its own port: the loop would
skip it and `up` would recreate the container on the next one.

**Do not ask whether a port is free before taking it.** Several Claude sessions
work these repos at the same time, so between the answer and the `up` another
one can take it, and the loser gets the very error the search existed to avoid.
Only the bind is atomic: let it fail and step to the next port. A probe that
opens the port itself (`exec 3<>/dev/tcp/...`) has the same race AND leaves that
descriptor open against whatever answered.

The loop stops on any failure that is not a taken port, so a broken compose file
or a missing image surfaces at once instead of being retried on twenty ports.

Pass the ports on the command line; a port belongs to one machine, not to the
repo. A bare `docker compose up` binds 5000 or fails with
`Bind for 0.0.0.0:5000 failed: port is already allocated`.

Two wrong ways out of a taken port:

- **Do not edit `docker-compose.yml`.** It is committed, so a port picked for
  one machine moves the server for everybody who pulls.
- **Do not stop whatever holds 5000.** Other projects on this machine publish
  5000 from their own stacks, and stopping one kills unrelated work.

Each variable drives both the published port and the port Jekyll listens on, and
the two must stay equal: `--livereload` makes Jekyll inject a `<script>` aimed at
the port it believes it is serving, so a mismatch yields a site that loads
perfectly and silently stops refreshing.

Prefer detached stacks. A foreground server dies with the shell that started it,
and this Docker daemon is shared with other stacks.

`docker-compose.yml` pins `user: "${UID:-1000}:${GID:-1000}"` so files the
container writes into the repo are committable. If Jekyll dies at boot with
`EACCES` on `.jekyll-cache`, the tree still holds root-owned artifacts from
before that change; the comment above that line has the one-time cleanup.
