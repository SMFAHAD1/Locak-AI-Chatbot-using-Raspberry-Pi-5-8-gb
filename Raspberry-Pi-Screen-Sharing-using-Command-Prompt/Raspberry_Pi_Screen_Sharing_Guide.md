# Raspberry Pi 5 Remote Screen Sharing

*Step-by-step guide: Windows laptop → SSH → VNC → Raspberry Pi Connect (browser)*

## Overview

This guide shows how to control the desktop of a Raspberry Pi 5 from a Windows laptop, using only the Command Prompt and a web browser. No extra app is needed on the laptop.

The process has four parts:

- **Part 1** – Log in to the Pi over SSH from Windows Command Prompt
- **Part 2** – Enable the VNC server with `raspi-config`
- **Part 3** – Install and sign in to Raspberry Pi Connect, then start screen sharing
- **Part 4** – Go offline, and reconnect later

### What you need

- A Raspberry Pi 5 powered on and connected to the same network as your laptop
- A Windows laptop with Command Prompt (SSH is built in to Windows 10/11)
- The Pi username and password (in this setup: user `smfahadpi5`, hostname `SMFahadPi5.local`)
- A free Raspberry Pi ID account (sign up at https://connect.raspberrypi.com)

> **Note:** Use your own username and hostname wherever you see `smfahadpi5@SMFahadPi5.local` in this guide. When you type a password in the terminal, no characters are shown. That is normal.

## Part 1: Connect to the Pi with SSH

1. On your laptop, press the **Windows key**, type `cmd`, and open **Command Prompt** (black window).
2. Type the following and press **Enter**:

   ```bash
   ssh smfahadpi5@SMFahadPi5.local
   ```

3. The **first time only**, Windows shows a message that the authenticity of the host can’t be established. Type `yes` and press **Enter**. This saves the Pi to your list of known hosts.
4. Enter the Pi password when asked and press **Enter**.
5. You are connected when you see a prompt like this (green text):

   ```text
   smfahadpi5@SMFahadPi5:~ $
   ```

## Part 2: Enable the VNC Server

Everything in this part happens inside the same SSH terminal window. No separate app is needed.

### 2.1 Open the configuration tool

1. At the `smfahadpi5@SMFahadPi5:~ $` prompt, type:

   ```bash
   sudo raspi-config
   ```

2. Press **Enter**. If it asks for your password again, type it and press **Enter**.
3. A blue menu screen appears inside the terminal. This is `raspi-config`, a menu-based tool titled “Raspberry Pi Software Configuration Tool”.

### 2.2 Turn VNC on

1. Use the **down arrow key** twice to move from “1 System Options” to **“3 Interface Options”** (it highlights in red). Press **Enter**.
2. A new menu appears (Camera, SSH, VNC, etc.). Press the **down arrow** until **VNC** is highlighted, then press **Enter**.
3. It asks: “Would you like the VNC Server to be enabled?” Make sure **Yes** is highlighted (use the left/right arrows if needed) and press **Enter**.
4. An OK confirmation screen appears. Press **Enter**.
5. Back at the main menu, press the **right arrow key** to highlight **&lt;Finish&gt;** (bottom right) and press **Enter**.

### 2.3 Reboot the Pi

If it asks about rebooting, choose **Yes**. If it does not ask, reboot manually:

```bash
sudo reboot
```

Your SSH session disconnects with a message like `client_loop: send disconnect: Connection reset`. This is normal. The Pi is restarting. Wait about 1 minute before continuing.

> **Note:** When VNC is enabled successfully, the terminal shows a line starting with “Created symlink … wayvnc.service”.

## Part 3: Install Raspberry Pi Connect

### 3.1 Reconnect to the Pi

1. In Command Prompt, log in to the Pi again:

   ```bash
   ssh smfahadpi5@SMFahadPi5.local
   ```

### 3.2 Update and install

2. Update the package list:

   ```bash
   sudo apt update
   ```

3. Install Raspberry Pi Connect:

   ```bash
   sudo apt install rpi-connect -y
   ```

> **Note:** If you use Raspberry Pi OS **Lite** (no desktop), the installer also asks you to run `loginctl enable-linger`. This lets services keep running when you are not logged in.

### 3.3 Sign in

4. Start the sign-in process:

   ```bash
   rpi-connect signin
   ```

5. The terminal prints a link like `https://connect.raspberrypi.com/verify/XXXX-XXXX` that contains a one-time code.
6. Copy this link and open it in your laptop browser. Log in with your Raspberry Pi ID if asked.
7. Give the device a name (for example, “SMFahadPi5”) and click **OK**.
8. The browser shows **“Device sign in successful”**, and the terminal shows **“Signed in”**.

### 3.4 Start screen sharing

1. In your browser, go to **https://connect.raspberrypi.com/devices**.
2. Refresh the page. Your Pi should now appear in the list.
3. Click the device and choose **Screen sharing**. The Pi desktop opens right in your browser tab, with no extra app needed.

## Part 4: Going Offline and Reconnecting

### 4.1 Take the Pi offline

SSH into the Pi first, then run one of the following.

**Option A: Just unlink from Connect (the Pi keeps running)**

```bash
ssh smfahadpi5@SMFahadPi5.local
rpi-connect signout
```

The device shows as offline in the Devices list, while the Pi itself stays powered on.

**Option B: Fully shut down the Pi**

```bash
ssh smfahadpi5@SMFahadPi5.local
sudo shutdown -h now
```

The Pi powers off completely and shows “Offline” in Connect. You must physically power it back on to use it again.

### 4.2 Reconnect later

1. Open Command Prompt and log in to the Pi:

   ```bash
   ssh smfahadpi5@SMFahadPi5.local
   ```

2. Check the Connect status:

   ```bash
   rpi-connect status
   ```

   If it shows `Signed in: no`, continue with the next steps.

3. Turn Raspberry Pi Connect on:

   ```bash
   rpi-connect on
   ```

   You should see “Raspberry Pi Connect started”.

4. Sign in again:

   ```bash
   rpi-connect signin
   ```

5. The terminal prints a new verification link and shows “Waiting for a response…”. Open the link in your browser to approve the sign-in.
6. Go to **https://connect.raspberrypi.com/devices**, click your Pi, and choose **Screen sharing**.

> **Tip:** Each sign-in link and code is one-time only. Always use the new link printed in the terminal, not an old one.

## Quick Command Reference

| Command | What it does |
|---|---|
| `ssh smfahadpi5@SMFahadPi5.local` | Log in to the Pi from Windows Command Prompt |
| `sudo raspi-config` | Open the Pi configuration menu (used to enable VNC) |
| `sudo reboot` | Restart the Pi |
| `sudo apt update` | Refresh the list of available software |
| `sudo apt install rpi-connect -y` | Install Raspberry Pi Connect |
| `rpi-connect signin` | Get a link to link the Pi to your account |
| `rpi-connect status` | Check whether the Pi is signed in |
| `rpi-connect on` | Start the Raspberry Pi Connect service |
| `rpi-connect signout` | Unlink the Pi from Connect (Pi stays powered on) |
| `sudo shutdown -h now` | Power the Pi off completely |

## Troubleshooting

- **Cannot connect with the .local name:** make sure the laptop and Pi are on the same network, and check that the hostname is typed correctly (it is not case-sensitive).
- **Device is not in the Devices list:** refresh the page, then run `rpi-connect status` on the Pi to confirm it is signed in.
- **Status says “Signed in: no”:** run `rpi-connect on`, then `rpi-connect signin` again.
- **Password does not appear as you type:** this is normal in Linux terminals. Type it and press Enter.
