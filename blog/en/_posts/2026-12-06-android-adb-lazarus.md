---
layout: post
title: "android-adb-lazarus, wireless adb that comes back by itself"
tags: [android, networking, tools]
description: "Android switches wireless debugging off at every reboot and every wifi change, and brings it back on a random port and sometimes a new address. adb-lazarus is a 24 KB app that switches it back on, and a watcher that finds the phone again..."
related:
  - /blog/en/2026/10/27/cmdfound.html
  - /blog/en/2026/10/27/code-freeze.html
  - /blog/es/2026/03/27/la-brecha-invisible-herramientas-para-dirigir-la-ia.html
---

## {{ page.title }}

###### {{ page.date | date_to_string }}

*[Versión en español](#es), más abajo.*

For about a month my agents have been driving a phone over wireless adb, every
day and on a schedule, with adb in a docker container on WSL2. Every few days
the link died and I had to walk to the phone, switch wireless debugging back
on, and type the new address and port into the chat. Same thing after every
system update that rebooted it at night. At some point it stopped being funny.

[android-adb-lazarus](https://github.com/nebulosa/android-adb-lazarus) is
an apk that switches debugging back on from the phone itself, and a small
script on the computer that finds the phone again, whatever address and port
it came back on.

     reboot ──────────► Android switches off: USB + wireless debugging
     wifi re-joins ───► Android switches off:       wireless debugging

     PHONE     app "ADB Lazarus": four triggers
               boot · alarm every 5 min · "wifi connected" · system jobs
                 └─► writes adb_enabled = 1, adb_wifi_enabled = 1
                 └─► adb listens again, on a RANDOM port
                           │
                           │  the LAN
                           │
     COMPUTER  adb-lazarus-watch.sh
               link up? ─ yes ─► nothing to do
                  │ no
                  ▼
               1 last address: last port, then port 5555
               2 one knock on 5555 at every address of the LAN
               3 port sweep, only on hosts that may be the phone
                  │ connected, and the serial number matches
                  ▼
               opens port 5555 if shut, writes "ip:port" to a state file

### What did not work

- **A keepalive loop**, `adb connect` to the last address every so often. It
  only helps while the link is still up.
- **A fixed address**, first a DHCP reservation and then a list of known ones.
  In one day the phone showed up at two addresses with two MACs, and sweeping
  ports on an address that answers nothing cost 2 min 43 s per round.
- **mDNS**, which is how adb is supposed to learn the port
  (`_adb-tls-connect`). WSL2's NAT and docker's bridge do not see the
  multicast of the LAN, so I sweep TCP ports instead.
- **An automation app** holding the permission and a flow that rewrites the
  settings. It stopped at its EULA screen, which the agent would not accept
  in my name, so I ended up with an app of my own.

### The phone

There are two builds in the
[latest release](https://github.com/nebulosa/android-adb-lazarus/releases/latest):

- `adb-lazarus-core.apk`, 24 KB, for a phone on your own network. It has no
  `INTERNET` permission.
- `adb-lazarus-full.apk`, 124 KB, the same plus remote access, for a phone
  somewhere else.

Either installs over the other and keeps its settings. Both write two system
settings back to 1 whenever they find them off:

    Settings.Global.putInt(r, "adb_enabled", 1);
    Settings.Global.putInt(r, "adb_wifi_enabled", 1);

USB debugging has to stay on even without a cable, because with both switches
off Android stops the adb daemon and the fixed port goes with it.

That needs `WRITE_SECURE_SETTINGS`, a permission no app can ask for on screen,
but that adb can grant once:

    $ adb install adb-lazarus-core.apk
    $ adb shell pm grant io.nebulosa.adblazarus android.permission.WRITE_SECURE_SETTINGS
    $ adb shell pm grant io.nebulosa.adblazarus android.permission.POST_NOTIFICATIONS
    $ adb shell dumpsys deviceidle whitelist +io.nebulosa.adblazarus
    $ adb shell cmd appops set io.nebulosa.adblazarus AUTO_REVOKE_PERMISSIONS_IF_UNUSED ignore
    $ adb shell cmd appops set io.nebulosa.adblazarus SYSTEM_ALERT_WINDOW allow

Then open it once, because Android delivers no boot broadcast to an app that
was never opened, and exempt it from the vendor's battery manager if the phone
has one.

Most of the work went into getting the app to run at all, because the vendor's
battery manager holds background work back. The first version had only
scheduled jobs, and after 7 min 30 s with debugging off nothing had happened:
MagicOS releases jobs in batches about every 25 minutes. It also froze the
2 minute tick of a foreground service. An exact alarm did fire on time. The
app keeps all four:

- A boot receiver.
- An exact alarm every 5 minutes, that also restarts the service.
- A foreground service, told by the system when wifi connects or when one of
  the two settings changes.
- Two persisted jobs, as a safety net.

All of them run before the first unlock, so nobody has to type the PIN after a
reboot at night.

MediaTek's DuraSpeed goes further: it stops idle apps and then refuses to start
their services and jobs. There the app relies on the alarm, which is let
through, and if 12 minutes go by without any trigger, on a second alarm that
opens an empty screen for an instant. `SYSTEM_ALERT_WINDOW` is only for that
screen.

It builds with the SDK's own tools, no Gradle:

    $ cd app
    $ docker run --rm -v "$PWD/..":/repo -w /repo/app ghcr.io/cirruslabs/android-sdk:35 sh build.sh core

### The computer

The watcher only searches while the link is down, cheapest attempt first:

1. The last address that worked, on its last port and on port 5555.
2. One knock on port 5555 at each of the 254 addresses of the LAN, about 3
   seconds. `adb tcpip 5555` survives a wifi change, but not a reboot.
3. A sweep of ports 30000-49999, for the random port. After connecting it runs
   `adb tcpip 5555` again if that port was shut.

The sweep is slow, and it should only hit the phone: other devices on the LAN
may have adb open too (a television shows an authorization dialog every time
something connects to it). So the watcher identifies the phone by its serial
number, and remembers the MACs it has had (Android uses one per wifi network)
and those of the other devices, which it does not try again.

It is one shell script and one python file, started from cron:

    */5 * * * * flock -n $HOME/.adb-lazarus.lock $HOME/android-adb-lazarus/watcher/adb-lazarus-watch.sh >> $HOME/.adb-lazarus.log 2>&1

And whatever drives the phone reads the address from the state file:

    $ adb -s "$(cat ~/.cache/adb-lazarus/address)" shell getprop ro.product.model

### Remote access

The full build reaches a phone on another wifi without a VPN and without
opening a port on its router. It keeps an outgoing SSH session to a machine of
yours that is always on, and your computer reaches adb through it. adb's own
pairing and encryption go from end to end. If the session is cut the app keeps
trying, and holds the phone awake for the first retries.

It is off until you switch it on, and
[the steps](https://github.com/nebulosa/android-adb-lazarus#remote-access) are
in the repo.

### Measured

On one phone (Honor JDY-LX3, Android 16, MagicOS 10), with the watcher on WSL2
and adb in a docker container, and with the app built before it got its public
name:

- Reboot: both switches written 3 min 28 s after the reboot command, as soon as
  the phone was up.
- Phone at an address the watcher did not know, port 5555 open: link back in
  17 s.
- Same, with port 5555 unusable (the state after a reboot): recognised by its
  MAC, swept, link back in 11 s.

### Security

This is for a development phone on a network you trust. Wireless debugging
stays on and port 5555 stays open to the LAN; adb still asks for a paired key,
so the phone is as safe as the computers holding that key and the network they
share. `WRITE_SECURE_SETTINGS` lets an app change any protected setting; this
one writes those two and, with remote access on, the expiry of the pairings.

### Requirements

- Android 14 or newer, and the wifi network accepted once for wireless
  debugging ("Always allow on this network"). On a new network somebody still
  has to tap that dialog.
- Android revokes adb authorizations after 7 days unless the developer option
  "Disable adb authorization timeout" is set; with remote access on, the app
  sets it. If the pairing is lost anyway, somebody has to pair again with the 6
  digit code.
- The computer on the same /24 as the phone, for the watcher.

That's it, happy hacking! &#128522;

---

## android-adb-lazarus, adb inalámbrico que vuelve solo {#es}

Desde hace más o menos un mes mis agentes manejan un teléfono por adb inalámbrico, todos los días y con horario, con adb en un contenedor de docker sobre WSL2. Cada pocos días el enlace se moría y me tocaba ir al teléfono, encender otra vez la depuración inalámbrica y escribir en el chat la dirección y el puerto nuevos. Lo mismo después de cada actualización del sistema que lo reiniciaba de noche. En algún momento dejó de ser gracioso.

[android-adb-lazarus](https://github.com/nebulosa/android-adb-lazarus) es un apk que vuelve a encender la depuración desde el propio teléfono, y un script pequeño en la computadora que lo vuelve a encontrar, en la dirección y el puerto con los que haya vuelto.

     reinicio ────────► Android apaga: depuración USB + inalámbrica
     wifi reconecta ──► Android apaga:                  inalámbrica

     TELÉFONO  app "ADB Lazarus": cuatro disparadores
               arranque · alarma cada 5 min · "wifi conectado" · jobs
                 └─► escribe adb_enabled = 1, adb_wifi_enabled = 1
                 └─► adb escucha otra vez, en un puerto AL AZAR
                           │
                           │  la red local
                           │
     PC        adb-lazarus-watch.sh
               ¿hay enlace? ─ sí ─► nada que hacer
                  │ no
                  ▼
               1 última dirección: último puerto, luego el 5555
               2 un toque al 5555 en cada dirección de la red
               3 barrido de puertos, solo en equipos que pueden ser el teléfono
                  │ conectó, y el número de serie coincide
                  ▼
               abre el puerto 5555 si está cerrado, escribe "ip:puerto" en un archivo

### Lo que no funcionó

- **Un ciclo de keepalive**, `adb connect` a la última dirección cada tanto. Solo sirve mientras el enlace sigue arriba.
- **Una dirección fija**, primero una reserva de DHCP y después una lista de direcciones conocidas. En un solo día el teléfono apareció en dos direcciones con dos MAC, y barrer puertos en una dirección que no contesta nada costaba 2 min 43 s por ronda.
- **mDNS**, que es como adb debería conocer el puerto (`_adb-tls-connect`). El NAT de WSL2 y el puente de docker no ven el multicast de la red local, así que barro puertos TCP.
- **Una app de automatización** con el permiso y un flujo que reescribe los ajustes. Se quedó en la pantalla de su EULA, que el agente no quiso aceptar en mi nombre, así que terminé con una app propia.

### El teléfono

Hay dos versiones en la [última release](https://github.com/nebulosa/android-adb-lazarus/releases/latest):

- `adb-lazarus-core.apk`, 24 KB, para un teléfono en tu propia red. No tiene el permiso `INTERNET`.
- `adb-lazarus-full.apk`, 124 KB, lo mismo más el acceso remoto, para un teléfono en otro lugar.

Cualquiera se instala sobre la otra y conserva los ajustes. Las dos vuelven a poner en 1 dos ajustes del sistema cuando los encuentran apagados:

    Settings.Global.putInt(r, "adb_enabled", 1);
    Settings.Global.putInt(r, "adb_wifi_enabled", 1);

La depuración por USB tiene que quedar encendida aunque no haya cable, porque con los dos ajustes apagados Android detiene el demonio de adb y el puerto fijo se va con él.

Para eso hace falta `WRITE_SECURE_SETTINGS`, un permiso que ninguna app puede pedir en pantalla, pero que adb puede conceder una vez:

    $ adb install adb-lazarus-core.apk
    $ adb shell pm grant io.nebulosa.adblazarus android.permission.WRITE_SECURE_SETTINGS
    $ adb shell pm grant io.nebulosa.adblazarus android.permission.POST_NOTIFICATIONS
    $ adb shell dumpsys deviceidle whitelist +io.nebulosa.adblazarus
    $ adb shell cmd appops set io.nebulosa.adblazarus AUTO_REVOKE_PERMISSIONS_IF_UNUSED ignore
    $ adb shell cmd appops set io.nebulosa.adblazarus SYSTEM_ALERT_WINDOW allow

Después hay que abrirla una vez, porque Android no entrega el aviso de arranque a una app que nunca se abrió, y exentarla del administrador de batería del fabricante si el teléfono tiene uno.

Casi todo el trabajo se fue en lograr que la app corriera, porque el administrador de batería del fabricante frena lo que va en segundo plano. La primera versión tenía solo jobs programados, y a los 7 min 30 s con la depuración apagada no había pasado nada: MagicOS suelta los jobs en tandas cada 25 minutos más o menos. También congeló el tic de 2 minutos de un servicio en primer plano. Una alarma exacta sí disparó a tiempo. La app conserva los cuatro:

- Un receptor de arranque.
- Una alarma exacta cada 5 minutos, que además reinicia el servicio.
- Un servicio en primer plano, al que el sistema avisa cuando el wifi conecta o cuando cambia uno de los dos ajustes.
- Dos jobs persistentes, como red de seguridad.

Todos corren antes del primer desbloqueo, así que nadie tiene que escribir el PIN después de un reinicio nocturno.

DuraSpeed, de MediaTek, va más lejos: detiene las apps inactivas y luego se niega a arrancar sus servicios y jobs. Ahí la app depende de la alarma, que sí pasa, y si transcurren 12 minutos sin ningún disparador, de una segunda alarma que abre por un instante una pantalla vacía. `SYSTEM_ALERT_WINDOW` es solo para esa pantalla.

Se compila con las herramientas del propio SDK, sin Gradle:

    $ cd app
    $ docker run --rm -v "$PWD/..":/repo -w /repo/app ghcr.io/cirruslabs/android-sdk:35 sh build.sh core

### La computadora

El script solo busca mientras no hay enlace, empezando por lo más barato:

1. La última dirección que funcionó, en su último puerto y en el 5555.
2. Un toque al puerto 5555 en cada una de las 254 direcciones de la red, unos 3 segundos. `adb tcpip 5555` sobrevive a un cambio de wifi, pero no a un reinicio.
3. Un barrido de los puertos 30000-49999, por el puerto aleatorio. Al conectar vuelve a ejecutar `adb tcpip 5555` si ese puerto estaba cerrado.

El barrido es lento y solo debería tocar al teléfono: otros equipos de la red también pueden tener adb abierto (una televisión muestra un diálogo de autorización cada vez que algo se le conecta). Por eso el script identifica al teléfono por su número de serie, y recuerda las MAC que ha tenido (Android usa una por cada red wifi) y las de los demás equipos, a los que no vuelve a intentar.

Es un script de shell y un archivo de python, lanzados desde cron:

    */5 * * * * flock -n $HOME/.adb-lazarus.lock $HOME/android-adb-lazarus/watcher/adb-lazarus-watch.sh >> $HOME/.adb-lazarus.log 2>&1

Y lo que sea que maneje el teléfono lee la dirección del archivo de estado:

    $ adb -s "$(cat ~/.cache/adb-lazarus/address)" shell getprop ro.product.model

### Acceso remoto

La versión full llega a un teléfono en otro wifi sin VPN y sin abrir un puerto en su router. Mantiene una sesión SSH saliente hacia una máquina tuya que está siempre encendida, y tu computadora llega a adb a través de ella. El emparejamiento y el cifrado de adb van de punta a punta. Si la sesión se corta, la app sigue intentando, y mantiene despierto el teléfono durante los primeros intentos.

Está apagado hasta que lo enciendes, y [los pasos](https://github.com/nebulosa/android-adb-lazarus#remote-access) están en el repo.

### Medido

En un teléfono (Honor JDY-LX3, Android 16, MagicOS 10), con el script en WSL2 y adb en un contenedor de docker, y con la app compilada antes de recibir su nombre público:

- Reinicio: los dos ajustes escritos 3 min 28 s después de la orden de reinicio, en cuanto el teléfono estuvo arriba.
- Teléfono en una dirección que el script no conocía, con el puerto 5555 abierto: enlace de vuelta en 17 s.
- Lo mismo, con el puerto 5555 inservible (el estado tras un reinicio): reconocido por su MAC, barrido, enlace de vuelta en 11 s.

### Seguridad

Esto es para un teléfono de desarrollo en una red de confianza. La depuración inalámbrica queda encendida y el puerto 5555 queda abierto a la red local; adb sigue pidiendo una llave emparejada, así que el teléfono es tan seguro como las computadoras que tienen esa llave y la red que comparten. `WRITE_SECURE_SETTINGS` deja que una app cambie cualquier ajuste protegido; esta escribe esos dos y, con el acceso remoto encendido, la caducidad de los emparejamientos.

### Requisitos

- Android 14 o más nuevo, y la red wifi aceptada una vez para la depuración inalámbrica («Permitir siempre en esta red»). En una red nueva alguien todavía tiene que tocar ese diálogo.
- Android revoca las autorizaciones de adb a los 7 días, a menos que esté activa la opción de desarrollador «Inhabilitar tiempo de espera de autorización de adb»; con el acceso remoto encendido, la app la activa. Si el emparejamiento se pierde de todos modos, alguien tiene que emparejar otra vez con el código de 6 dígitos.
- La computadora en el mismo /24 que el teléfono, para el script.

Listo, happy hacking &#128523;
