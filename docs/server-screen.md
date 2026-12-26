# The server's screen

> [Home](../README.md) · [First start](first-start.md) · [Commands](commands.md) ·
> [Installing ZerOS](installation.md) · [FAQ](faq.md)

A monitor on the server shows ZerOS. It helps you set the server up, tells you when something needs
you, and repairs ZerOS on the day your browser cannot open it. Apps, files and settings stay in the
browser.

You do not need a monitor. Everything here is also in the browser or in [a command](commands.md).

**Where it is on:** servers installed from the ISO or a flashed image, from version 1.7.0. On a server
you installed with the one-line installer, or updated from an older version, turn it on yourself:

```bash
sudo zeros screen --on
```

`sudo zeros screen --off` brings the text login back.

**How to use it:** a mouse, or Tab and the arrow keys to move, Enter to press, Esc to go back. It turns
off after 5 minutes; any key or the mouse wakes it.

## The main screen

![Your server is ready](../gallery/screen-ready.png)

It shows the address of your server, a QR code that opens it, and whether everything is running.
With Tailscale connected, it also shows the address for when you are away.

| Button | What it does |
| --- | --- |
| **Create it here** | Creates the first account with the server's own keyboard. Only before there is one |
| **Status** | What the server is doing now |
| **Network** | Shows the cable, and connects to Wi-Fi |
| **Maintenance** | Update, repair, a new password, a problem report |
| **Terminal** | The text login. Off until there is an account to sign in with |
| **Restart**, **Turn off** | Ask first, and say if a backup is still running |

### When something needs you

![Two problems on the main screen](../gallery/screen-attention.png)

Warnings you have not read yet appear here in plain words. Open ZerOS in your browser to fix them; a
warning goes away once you have read it there.

## Network

![Choosing a Wi-Fi network](../gallery/screen-network.png)

Choose your Wi-Fi, type its password and press **Connect**. **Show** lets you check what you typed.
Before the first account anybody at the server can do this; afterwards an administrator has to sign in.

If the Wi-Fi list is empty, the server has no Wi-Fi adapter or its system manages Wi-Fi itself. Use a cable.

## Status

![Processor, memory, disks and network](../gallery/screen-status.png)

Processor, memory, graphics card if there is one, every disk, and the network. It only shows; to stop an
app or see more, open Task Manager in the browser.

## Maintenance

![The Maintenance page](../gallery/screen-maintenance.png)

| Entry | What it does |
| --- | --- |
| **Update ZerOS** | Installs the newest version after checking its signature. If the new one does not start, the old one comes back by itself |
| **Repair ZerOS** | Looks for missing or stopped parts, shows you what it would do, and does it when you agree. Apps, files and accounts are not changed |
| **Forgot password** | Sets a new password with your recovery code, and gives you the next code |
| **Save a problem report** | Writes ZerOS's logs and the state of the server to a USB stick, so you can ask for help. Anything that looks like a password is removed, but read the file before you send it |

![What a repair would do](../gallery/screen-repair.png)

Update, Repair and the report ask for an administrator's username and password, and for a code if that
account has two-factor sign-in. While ZerOS does not answer at all it cannot check anybody, so these
work without it: they only put ZerOS itself back in order.

## The terminal

Press **Terminal**, or Alt+F2, and sign in with the username and password you chose when you created the
first account. To come back to the screen, press **Alt+F1** or type:

```bash
zeros screen
```

Drag with the mouse to select text, and press the right button to paste. The terminal's password is
separate from ZerOS's: changing one does not change the other. Change the terminal's with `passwd`.
