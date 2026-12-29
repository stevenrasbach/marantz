# Marantz Control for the NR1605

A network-based remote control app that controls earlier versions of Marantz network receivers from any phone, tablet, or computer in your home. It was built for the **Marantz NR1605** and may work with [other models from around the same time](#will-it-work-with-my-receiver).

Created by [Steven Rasbach](https://github.com/stevenrasbach), built with [Claude](https://claude.ai).

**This is an unofficial, free project.** It isn't made, supported or endorsed by Marantz or Denon.

It runs in **Docker** on a computer or server in your home. There's nothing to build and no account to create. [Jump to the install steps](#install-with-docker), or if you've never used Docker, follow the [beginner's guide](docs/docker-for-beginners.md).

<p>
  <img src="docs/desktop.png" width="540" alt="Marantz Control on a computer, with power, volume, source and sleep timer controls">
  <img src="docs/phone.png" width="235" alt="Marantz Control on a phone">
</p>

*Screenshots use a simulated receiver.*

## Why this exists

Marantz's current app, **Marantz AVR Remote**, in the Apple App Store and Google Play, doesn't work with the NR1605. [Marantz lists support](https://support-uk.marantz.com/app/answers/detail/a_id/4232/~/marantz-2016-avr-remote-app) for the NR1506, NR1606, SR5010, SR6010, SR7010 and AV7702mkII from 2015, the AV8802(A), and newer network models. The NR1605 came out before those.

The receiver itself can still be controlled over your network. It uses an older set of commands, the same ones behind the receiver's own built-in web page. This app sends those commands from a simpler page that works well on a phone.

### Will it work with my receiver?

The NR1605 is the only model this has been used with. The others below are the best candidates, based on their age and on reports that several of them use the same kind of commands. **None of them have been tested with this app.**

| Group | Models | Chance it works |
|---|---|---|
| **Built for** | NR1605 | Works |
| **Marantz 2014** | SR5009, SR6009, SR7009, AV7702 | Very good, not tested |
| **Marantz 2013** | NR1504, NR1604, SR5008, SR6008, SR7008 | Very good, not tested |
| **Denon 2014** (Marantz's sister brand) | AVR-X1100W, AVR-X2100W, AVR-X3100W, AVR-X4100W, AVR-X5200W | Good, not tested |
| **Marantz 2011–2012** | NR1602, NR1603, SR5006, SR5007, SR6007, SR7007 | Possible, not tested |
| **Marantz 2015** | NR1506, NR1606, SR5010, SR6010, SR7010 | Possible, but Marantz's own app supports these |
| **2016 and newer** | Such as the SR6013 | Unlikely. Most use different commands, so use the manufacturer's app. |

**Use it at your own risk**, especially on a model that hasn't been tested. On other models, some source buttons may not match your receiver's inputs, especially on Denon.

**To check yours**, open this address in a browser on your home network, using your receiver's IP address:

```
http://YOUR-RECEIVER-IP/goform/formMainZone_MainZoneXml.xml
```

If you see text that includes `MasterVolume` and `InputFuncSelect`, there's a good chance it will work. If you get an error or a different page, it probably won't.

**Tried it on another model?** Please [open an issue](https://github.com/stevenrasbach/marantz/issues) with your model number and which of these worked: power, volume, mute, sources and sleep timer. I'll update the table.

## What it controls

- Power on and standby. **Turning it off takes two presses** to prevent accidents: press once, then again within 3 seconds while the button is red. Turning it on takes one.
- Volume, with a slider or hold-to-repeat buttons, and mute. **The slider jumps to wherever you tap**, so the app won't go above 0 dB (80 on a 0–98 display). That can still be very loud. If your receiver has a volume limit setting, use it too.
- 15 sources, including Blu-ray, Bluetooth, TV audio and internet radio
- Sleep timer: 30, 60 or 90 minutes

It controls the main zone only.

## Install with Docker

> **New to Docker?** The [step-by-step beginner's guide](docs/docker-for-beginners.md) explains what it is in plain English and walks you through everything on a Windows PC or Mac.

You need:

- The receiver connected to your home network
- A computer or server that stays on, such as a Linux server, NAS or Raspberry Pi
- [Docker](https://docs.docker.com/get-started/get-docker/) with Docker Compose on that computer. Docker Desktop includes Compose.
- Git, to download the app

### Quick start

If you already use Docker, this is all you need:

```bash
git clone https://github.com/stevenrasbach/marantz.git
cd marantz
cp .env.example .env
nano .env                # set RECEIVER_IP to your receiver's address
docker compose up -d
```

Then open `http://YOUR-SERVER-IP:8088`.

The rest of this section covers the same steps in more detail.

### 1. Find your receiver's IP address

Look in the receiver's on-screen **Setup** menu under **Network**, or in your router's list of connected devices. It looks something like `192.168.1.100`.

Two settings are worth changing:

- **Reserve the address in your router** (often called a DHCP reservation or static IP). Otherwise it can change, and the app will stop connecting.
- **Turn on the receiver's network control in standby**, in its Network settings. Without it, the app may not be able to turn the receiver on.

### 2. Download the app

```bash
git clone https://github.com/stevenrasbach/marantz.git
cd marantz
cp .env.example .env
```

### 3. Add your receiver's IP address

Open the new `.env` file in any text editor. For example:

```bash
nano .env
```

Change the address after `RECEIVER_IP=` to your receiver's. Don't add `http://`, spaces or quotes:

```
RECEIVER_IP=192.168.1.100
PORT=8088
```

Save the file. In nano, press **Ctrl+O**, **Enter**, then **Ctrl+X**.

This is the only place the address goes. Change `PORT` only if something else already uses 8088.

### 4. Start the container

In the `marantz` folder, run:

```bash
docker compose up -d
```

The first time, Docker downloads a small nginx web server image. The container starts again by itself after a reboot, as long as Docker does.

On your phone or computer, open `http://YOUR-SERVER-IP:8088`. That's the address of the computer running Docker, not the receiver. The bottom of the page should say **Connected**.

### Add it to your phone's home screen

- **iPhone:** in Safari, tap **Share**, then **Add to Home Screen**.
- **Android:** in Chrome, open the menu, then tap **Add to Home screen**.

### If your receiver's address changes

Edit `RECEIVER_IP` in `.env`, then run `docker compose up -d` again.

## Manage the app

Run these in the `marantz` folder:

| To do this | Run this |
|---|---|
| Check that it's running | `docker compose ps` |
| See the logs | `docker compose logs` |
| Restart it | `docker compose restart` |
| Stop and remove the container | `docker compose down` |
| Update to the latest version | `git pull && docker compose up -d --force-recreate` |

Updating and removing the container both leave your `.env` file alone.

## Troubleshooting

| Problem | Try this |
|---|---|
| The page says **Unreachable** | Check the IP address in `.env`, that the receiver is plugged in and on your network, and that the test address above opens. |
| Docker says `RECEIVER_IP` is missing | You haven't created `.env` yet, or the address is blank. See steps 2 and 3. |
| Docker says the container name `marantz` is already in use | Another container has that name. Remove the old one if you don't need it, or change `container_name` in `docker-compose.yml`. |
| Docker says the port is already allocated | Change `PORT` in `.env` to another number, such as 8089, and run `docker compose up -d` again. |
| It won't turn the receiver on | Turn on network control in standby in the receiver's Network settings. |
| The volume doesn't match the receiver's display | The app always shows decibels. If your receiver shows 0–98, subtract 80: 40 on the receiver is −40 dB here. |
| A source works but isn't highlighted | This can happen if you've renamed that source on the receiver. |

For anything else, `docker compose logs` may show the cause.

## Security

There's no password, so anyone on your network can use the page. Don't open its port to the internet. To use it away from home, connect through a VPN.

## How it works

`index.html` is the whole app, and its fonts are in the `fonts` folder. Nothing is loaded from the internet when you use it. Docker runs the standard `nginx:alpine` web server, which serves that page and passes commands to the receiver, because browsers block a web page from contacting the receiver directly.

| Action | Request sent to the receiver |
|---|---|
| Read status | `GET /goform/formMainZone_MainZoneXml.xml` |
| Power | `GET /goform/formiPhoneAppPower.xml?1+PowerOn` or `PowerStandby` |
| Volume | `GET /goform/formiPhoneAppVolume.xml?1+-40` |
| Mute | `GET /goform/formiPhoneAppMute.xml?1+muteon` or `muteoff` |
| Source | `POST /MainZone/index.put.asp` with `PutZone_InputFunction/BT` |
| Sleep timer | `POST /MainZone/index.put.asp` with `PutSleepTimer/030` |

## License

[MIT License with the Commons Clause](LICENSE). In short, you're free to use, change and share this app, including at a business, but you can't sell it. The LICENSE file has the full terms.

The fonts have their own license, the SIL Open Font License: [Bebas Neue](fonts/LICENSE-bebas-neue.txt) and [DM Mono](fonts/LICENSE-dm-mono.txt).

This project comes with no warranty. It isn't affiliated with or endorsed by Marantz or Denon. Those names are trademarks of their owner and are used only to describe which receivers the app works with.
