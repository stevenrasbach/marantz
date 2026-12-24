# Marantz Control for the NR1605

A web page that controls an older Marantz network receiver from any phone, tablet or computer in your home. It was built for the **Marantz NR1605**.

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

On other models, some source buttons may not match your receiver's inputs, especially on Denon.

**To check yours**, open this address in a browser on your home network, using your receiver's IP address:

```
http://YOUR-RECEIVER-IP/goform/formMainZone_MainZoneXml.xml
```

If you see text that includes `MasterVolume` and `InputFuncSelect`, there's a good chance it will work. If you get an error or a different page, it probably won't.

**Tried it on another model?** Please [open an issue](https://github.com/stevenrasbach/marantz/issues) with your model number and which of these worked: power, volume, mute, sources and sleep timer. I'll update the table.

## What it controls

- Power on and standby. **Turning it off takes two presses** to prevent accidents: press once, then again within 3 seconds while the button is red. Turning it on takes one.
- Volume, with a slider or hold-to-repeat buttons, and mute
- 15 sources, including Blu-ray, Bluetooth, TV audio and internet radio
- Sleep timer: 30, 60 or 90 minutes

It controls the main zone only.

## Set it up

You need the receiver connected to your home network, and a computer or server that stays on and has Docker with Compose.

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

### 4. Start it

```bash
docker compose up -d
```

On your phone or computer, open `http://YOUR-SERVER-IP:8088`. That's the address of the computer running Docker, not the receiver. The bottom of the page should say **Connected**.

### Add it to your phone's home screen

- **iPhone:** in Safari, tap **Share**, then **Add to Home Screen**.
- **Android:** in Chrome, open the menu, then tap **Add to Home screen**.

### If your receiver's address changes

Edit `RECEIVER_IP` in `.env`, then run `docker compose up -d` again.

## Troubleshooting

| Problem | Try this |
|---|---|
| The page says **Unreachable** | Check the IP address in `.env`, that the receiver is plugged in and on your network, and that the test address above opens. |
| Docker says `RECEIVER_IP` is missing | You haven't created `.env` yet, or the address is blank. See steps 2 and 3. |
| It won't turn the receiver on | Turn on network control in standby in the receiver's Network settings. |
| The volume doesn't match the receiver's display | The app always shows decibels. If your receiver shows 0–98, subtract 80: 40 on the receiver is −40 dB here. |
| A source works but isn't highlighted | This can happen if you've renamed that source on the receiver. |

For anything else, `docker compose logs` may show the cause.

## Security

There's no password, so anyone on your network can use the page. Don't open its port to the internet. To use it away from home, connect through a VPN.

## How it works

`index.html` is the whole app. A small nginx web server serves it and passes commands to the receiver, because browsers block a web page from contacting the receiver directly.

| Action | Request sent to the receiver |
|---|---|
| Read status | `GET /goform/formMainZone_MainZoneXml.xml` |
| Power | `GET /goform/formiPhoneAppPower.xml?1+PowerOn` or `PowerStandby` |
| Volume | `GET /goform/formiPhoneAppVolume.xml?1+-40` |
| Mute | `GET /goform/formiPhoneAppMute.xml?1+muteon` or `muteoff` |
| Source | `POST /MainZone/index.put.asp` with `PutZone_InputFunction/BT` |
| Sleep timer | `POST /MainZone/index.put.asp` with `PutSleepTimer/030` |

## License

[GNU General Public License v3.0](LICENSE)

This is an unofficial project. It isn't affiliated with or endorsed by Marantz, whose name is a trademark of its owner.
