# New to Docker? Start here

This guide is for a Windows PC or Mac and assumes you've never used Docker. You'll copy and paste a few commands, but you don't need to know any programming.

## What is Docker?

Think of a **lunchbox**. Everything the app needs is packed inside, so you don't have to find and install the pieces yourself. Docker is the program that opens the lunchbox and runs what's in it.

Three words you'll see:

| Word | What it means |
|---|---|
| **Image** | The packed lunchbox, ready to use |
| **Container** | The lunchbox once it's open and running |
| **Docker Compose** | A note that tells Docker how to set everything up, so you only type one command |

## How this app uses it

```
Your phone  →  Your computer (running Docker)  →  Your receiver
```

Your phone opens a web page from your computer. When you tap a button, your computer passes the command to the receiver.

**The computer has to be on and awake for the app to work.** If it sleeps, the page stops loading. An always-on computer is best.

## Step 1: Install Docker Desktop

Docker Desktop is free for personal use.

- **Windows:** follow [Docker's Windows instructions](https://docs.docker.com/desktop/setup/install/windows-install/). If it mentions **WSL 2**, that's a Windows feature Docker needs, so say yes.
- **Mac:** follow [Docker's Mac instructions](https://docs.docker.com/desktop/setup/install/mac-install/). To choose the right download, open the Apple menu and click **About This Mac**. If it says **Apple M1** or any later M chip, choose Apple silicon. If it says **Intel**, choose Intel.

Open Docker Desktop and accept the agreement. You can skip signing in if it offers. Leave Docker Desktop running.

In its settings, turn on the option to start Docker Desktop when you sign in to your computer. Otherwise, you'll need to open it yourself after each restart.

## Step 2: Find your receiver's IP address

An IP address is like a house number for a device on your home network. It looks like `192.168.1.100`.

On your TV, open the receiver's **Setup** menu and look under **Network**. Write the number down.

## Step 3: Download the app

1. Go to the [app's GitHub page](https://github.com/stevenrasbach/marantz).
2. Click the green **Code** button, then **Download ZIP**.
3. Unzip the file:
   - **Windows:** right-click it and choose **Extract All**.
   - **Mac:** double-click it.

You'll have a folder called `marantz-main`. On Windows, there may be a second `marantz-main` folder inside the first. Use the one that contains `docker-compose.yml`.

## Step 4: Open a command window in that folder

This is a window where you type commands instead of clicking.

- **Windows:** open the folder, click the address bar at the top, type `powershell` and press **Enter**.
- **Mac:** open the **Terminal** app. Type `cd` and a space, drag the folder into the window, then press **Enter**.

## Step 5: Tell the app where your receiver is

Copy each line, paste it into the command window and press **Enter**.

**Windows:**

```powershell
cp .env.example .env
notepad .env
```

**Mac:**

```bash
cp .env.example .env
open -e .env
```

A small text file opens. Change the number after `RECEIVER_IP=` to the one you wrote down:

```
RECEIVER_IP=192.168.1.100
```

Save the file and close it.

## Step 6: Start the app

In the same command window, run:

```
docker compose up -d
```

The first time, this takes a moment to download what it needs. When it says **Started**, you're done.

On the same computer, open <http://localhost:8088>. You should see the remote, with **Connected** at the bottom.

## Step 7: Open it on your phone

Your phone needs your **computer's** IP address, which is different from the receiver's. In the command window, run:

- **Windows:** `ipconfig`, then look for **IPv4 Address**
- **Mac:** `ipconfig getifaddr en0`, and if nothing appears, try `ipconfig getifaddr en1`

With your phone on the same Wi-Fi, open `http://` followed by that number and `:8088`. For example:

```
http://192.168.1.50:8088
```

To make it feel like an app, [add it to your home screen](../README.md#add-it-to-your-phones-home-screen).

## If something goes wrong

| What you see | What to do |
|---|---|
| `docker` isn't recognized, or command not found | Docker Desktop isn't installed, or you need to close the command window and open a new one. |
| Cannot connect to the Docker daemon | Open Docker Desktop, wait until it says it's running, then try again. |
| No configuration file provided | The command window is in the wrong folder. Repeat step 4. |
| The page loads but says **Unreachable** | Check the receiver's number in step 5, then run `docker compose up -d` again. On a Mac, also check that Docker is allowed under **System Settings → Privacy & Security → Local Network**. |
| It works on the computer but not the phone | Make sure both are on the same Wi-Fi, not a guest network. If Windows asks about the firewall, allow Docker on **private** networks. |

## Turning it off

In the same folder, run:

```
docker compose down
```

To start it again, run `docker compose up -d`. Your settings are kept.

[← Back to the main page](../README.md)
