# First start: from a USB drive to your first app

> [Home](../README.md) · [The server's screen](server-screen.md) · [Commands](commands.md) ·
> [Installing ZerOS](installation.md) · [FAQ](faq.md)

This is the shortest way to a working server. You need a computer to become the server, a USB drive
of 2 GB or more, and a network cable or Wi-Fi.

Already have a Linux server you want to keep? Use the
[one-line installer](installation.md#on-a-linux-machine-you-already-have) instead and go on at step 4.

## 1. Write the USB drive

1. Download `zeros-<version>-x86-64-uefi.iso` from the
   [latest release](https://github.com/AmerAlreyahi/ZerOS-releases/releases/latest).
2. Write it to the USB drive with an image writer such as balenaEtcher or Rufus. **This erases the
   USB drive.** If Rufus asks, choose "DD image".

## 2. Start the computer from it

Plug the USB drive into the computer that becomes the server and turn it on. Open its boot menu,
often with F12, F11 or Esc, and choose the USB drive. Secure Boot can stay on, unless the server
needs NVIDIA's driver.

## 3. Install

![Choosing the disk](../gallery/installer-choose.png)

1. Choose the disk ZerOS should live on. The USB drive itself is not in the list.
2. Read what is on that disk, tick the box, and press **Erase and install**. **Everything on that disk
   is deleted.** Your other disks are not touched.
3. Wait. No internet is needed.
4. Remove the USB drive and press **Restart now**.

Use the mouse, or Tab, the arrow keys and Enter.

## 4. Create your account

After a few minutes the server shows this:

![The QR code that sets up the server](../gallery/screen-setup.png)

- **With a phone:** connect it to the same network and scan the QR code. There is nothing to type in
  but your name, a username and a password.
- **On another computer:** open `http://zeros.local`. If it asks for a setup token, type the code from
  the server's screen.
- **On the server itself:** press **Create it here**.

No network yet? Press **Choose Wi-Fi**, or plug in a cable.

## 5. Save your recovery code

![The recovery code](../gallery/screen-code.png)

ZerOS shows this code once. It sets a new password if you forget yours. Write it down or put it in a
password manager. You can make a new one at any time in **Settings → Account**.

## 6. Open ZerOS and add an app

Open `http://zeros.local` on any device at home, sign in, and open the **Store**. Choose an app, press
Install, and open it from the desktop.

Good next steps:

- **Settings → Account:** turn on two-factor sign-in. Any authenticator app works, such as Google
  Authenticator, Aegis or 2FAS.
- **Settings → Backups:** make a backup plan, to another drive or to a bucket away from home.
- **Settings → People:** add the others at home.
- **Remote Access:** reach your server from anywhere.

Something not working? See [the server's screen](server-screen.md) and
[If something doesn't work](installation.md#if-something-doesnt-work).
