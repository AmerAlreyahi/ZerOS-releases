# Commands

> [Home](../README.md) · [First start](first-start.md) · [The server's screen](server-screen.md) ·
> [Installing ZerOS](installation.md) · [FAQ](faq.md)

You can use ZerOS without ever typing a command. This page is for when you want to, or when the browser
does not open. Type them on the server: in its terminal, over SSH (`ssh <username>@zeros.local`), or in
the Terminal app in ZerOS.

## The ones you may need

| Command | When | The same with a button |
| --- | --- | --- |
| `sudo zeros repair` | ZerOS does not open, or something is missing | Server's screen → Maintenance → Repair ZerOS |
| `sudo zeros repair --dry-run` | See what a repair would do, without doing it | The list before **Repair now** |
| `sudo zeros reset-password` | You forgot your password and have no recovery code | "Forgot your password?" on the sign-in page, if you have the code |
| `sudo zeros reset-password --turn-off-two-factor` | You also lost your phone and its recovery codes | None. Another administrator can turn it off in Settings → People |
| `sudo zeros update` | Install the newest version | Settings → Maintenance, or the server's screen |
| `sudo zeros update --check` | Only see whether there is a newer version | The same places |
| `zeros version` | Which version is installed | Settings → About |
| `zeros screen` | Go from the server's terminal back to its screen | Alt+F1 |
| `sudo zeros screen --on` | Show ZerOS's screen on the server's monitor from now on | None |
| `sudo zeros screen --off` | Show the text login instead | None |

A repair changes nothing about your apps, files and accounts. If more than one person has an account,
add `--user <name>` to `reset-password`.

## Is it running?

```bash
systemctl status zeros-agent zeros
```

```bash
sudo docker ps --filter name=zeros
```

`zeros-agent` and `zeros` should be active, and `zeros-api-1` and `zeros-gateway-1` "Up".

## What does it say is wrong?

```bash
journalctl -u zeros-agent --since -10min
```

```bash
sudo docker logs --tail 100 zeros-api-1
```

```bash
sudo docker logs --tail 100 zeros-gateway-1
```

**Save a problem report** on the server's screen puts all of these in one file.

## Removing ZerOS

This keeps your data, so installing ZerOS again finds it:

```bash
sudo zeros uninstall
```

> [!WARNING]
> This also deletes every app with its data, and all accounts. It cannot be undone, and there is no
> button for it.
>
> `sudo zeros uninstall --purge --yes`

`zeros setup`, `zeros api`, `zeros agent` and `zeros gateway` are for the installer and the services. You
do not need to type them.
