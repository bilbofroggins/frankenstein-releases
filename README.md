# Frankenstein

A music, podcast and audiobook player for Mac and iPhone that plays from your own server. You need the server and at least one of the apps.

**There is no login.** Anyone who can reach your server can play, change and delete your library. Only updating the server needs approval. Keep it on a private network where you trust everyone, and never open it to the internet.

## 1. Install the server

You need:

- A Mac, or a Linux computer or NAS with systemd (Intel/AMD or ARM, 64-bit).
- [Docker](https://docs.docker.com/get-started/get-docker/) Engine 28 or later, with Compose 2.20 or later. Older ones can expose the server to your network. On a Mac, set Docker Desktop to start when you log in.
- A backup of your music and audiobooks. Setup doesn't change what is in your folders, but Frankenstein can add and delete files there when you ask it to.

On a Mac, install the [Mac app](#2-install-the-apps) first, so that setup can make that Mac the owner. Then open Terminal and run:

```sh
mkdir ~/Frankenstein && cd ~/Frankenstein
curl -fL https://github.com/bilbofroggins/frankenstein-releases/releases/latest/download/FrankensteinServer-darwin-universal.tar.gz | tar xz
./server.sh setup
```

On Linux, use the file for your processor: `FrankensteinServer-linux-amd64.tar.gz` for Intel and AMD, `FrankensteinServer-linux-arm64.tar.gz` for ARM. With sudo the server also starts at boot, and needs a folder that only root can change:

```sh
sudo mkdir /opt/frankenstein && cd /opt/frankenstein
curl -fL https://github.com/bilbofroggins/frankenstein-releases/releases/latest/download/FrankensteinServer-linux-amd64.tar.gz | sudo tar xz
sudo ./server.sh setup
```

Without sudo, use a folder of your own and an account that can use Docker. Setup tells you if updates would stop when you log out.

Keep the folder on a local disk, not a network share, and don't move or rename it later. The server itself never runs as root: with sudo it uses the account that ran sudo.

Setup checks your computer first, then asks for:

- **Music and audiobook folders.** Press Return to start with new, empty ones.
- **A Docker network**, only if your HTTPS proxy or Sockseek runs in Docker. Everything on that network can use your library.
- **Downloads from Soulseek:** none, through a [Sockseek](https://github.com/fiso64/sockseek) server you already run, or built in. Built in has **no VPN**, so other people there see your IP address.

It shows a summary and asks before it installs anything. Run setup again at any time to check or repair the server; it keeps your answers and your data.

**Using your own Sockseek:** give its address as the server's container sees it, such as `http://vpn:5030`, not `localhost`. Both need read and write access to the same, separate downloads folder. Setup asks for the folder's path on this computer and its path inside Sockseek.

## 2. Install the apps

- **Mac** (macOS 26 or later): download [FrankensteinMusic.zip](https://github.com/bilbofroggins/frankenstein-releases/releases/download/v0.1.10/FrankensteinMusic.zip), unzip it and move the app to Applications.
- **iPhone** (iOS 26 or later): through TestFlight, by invitation.

## 3. Connect

On the Mac that runs the server, choose **This Mac**.

Other devices need an HTTPS address for the server, such as `https://music.example.ts.net`. The server listens only on its own computer (`127.0.0.1:4534`), so put an HTTPS proxy in front of it. [Tailscale Serve](https://tailscale.com/kb/1312/serve) does this inside your private Tailscale network:

```sh
tailscale serve --bg 4534
```

With another proxy, use a trusted certificate, forward every path, keep the `Authorization` header, and let it listen only on your private network. A proxy in Docker on the network you named in setup reaches the server at `frankenstein-music:4534`. Check that a device outside your private network can't open the address.

## Updates

The Mac app shows new versions under **About Frankenstein** and **Check for Updates…**, the iPhone app under **Settings → About**. The server and the apps get new versions separately, so their numbers can differ. **Update** asks once, then installs what is new: the server's own updater and the server first, then the Mac app. Music stops on every device while the server restarts. The server backs up its database first, and goes back by itself if the new version doesn't start. iPhone updates come from TestFlight.

**The owner Mac** can update the server and decides which other devices can. Setup on a Mac makes that Mac the owner. Otherwise, connect the Mac app to the server, open **Settings → Server Updates**, choose **Make This Mac the Owner…** and run the command it shows in the server's folder.

**Other devices** ask for access in **Settings → Server Updates**. On the owner Mac, open the same page and approve the request with the same ID within five minutes. Both devices must use the same server, but its address may differ.

**Lost or replaced the owner Mac?** Choose **Make This Mac the Owner…** on another Mac. That cancels access for every device the old one approved.

## Commands

Run these in the server's folder, with sudo if you used it for setup.

| Command | What it does |
|---|---|
| `./server.sh setup` | Check or repair the server, or apply changes to `.env` |
| `./server.sh rollback` | Go back to the version and database from before the last update |
| `./server.sh uninstall` | Remove the server, but keep your database, settings and music |
| `./server.sh compose ps` | Show what is running |
| `./server.sh compose logs backend` | Show the server's log |
| `./server.sh compose stop` | Stop the server until `./server.sh compose up -d` |

Don't run plain `docker compose` here: it doesn't know the installed version.

Your answers are in `.env`. Edit it and run setup again to change them. Updates replace `server.sh`, `compose.yml` and `network.yml`, so don't put your own changes there. Keep the folder private: `.env`, `soulseek-password` and the output of `compose config` can contain passwords.

## If something goes wrong

- **The updater's log** is `updater.log` on a Mac. On Linux, use `sudo journalctl -u frankenstein-updater`, or `journalctl --user -u frankenstein-updater` if you installed without sudo.
- **The app stopped offering updates:** the updater isn't running. Start Docker and run setup again.
- **An update failed:** the app says why. If the new version never started, the updater has put back the previous version and database, and kept the failed one in `data/undone-*`. An approval that waits longer than ten minutes expires, so approve it again.
- **There is a `pending-version` file:** an update isn't finished. Don't delete the file or start an old version: the new one may already have changed the database. Read the server's log, then run setup again, or use `./server.sh rollback`.
- **Rollback** shows the backup's date and asks first, because changes made since then disappear. The replaced database stays in `data/undone-*`.
- **"Found a database without its current-version file":** find the version that last ran with `docker ps -a` (the image is `frankenstein-music:<version>`), write only that number to `current-version` and run setup again. Don't guess: an older version can damage the database.

The three newest database backups stay in `backups/`. They don't include your music, and they are on the same disk, so keep your own backups too.

**Moving to another computer:**

1. Update the old server, open every app once so that it syncs, then run `./server.sh uninstall` there.
2. Copy your music and audiobooks to the new computer and [install the server](#1-install-the-server) there.
3. On the new computer, run `./server.sh compose stop`. Replace everything in its `data/` with the old `data/`, owned by the same account as before, then run setup again.
4. Switch the apps to the new address and make a Mac the owner again. Downloads in the apps belong to the old address.

## Check the download yourself

Updates are always checked against a key inside the updater. To check the first download too, save this as `frankenstein.pem`:

```text
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEA71C2LbkmBHH+kbXAOO/YbIwfPDbLRAMVr1iShlodC8w=
-----END PUBLIC KEY-----
```

Download the archive and the `.sig` file next to it from the [release page](https://github.com/bilbofroggins/frankenstein-releases/releases/latest). With OpenSSL 3 or later (a Mac's built-in one can't do this):

```sh
file=FrankensteinServer-linux-amd64.tar.gz
openssl base64 -d -A -in "$file.sig" -out signature
openssl pkeyutl -verify -pubin -inkey frankenstein.pem -rawin -in "$file" -sigfile signature
```

Unpack it only if this prints `Signature Verified Successfully`.

## With your own service manager

`setup` needs systemd or a Mac. Elsewhere, unpack the download and use an account that isn't root and can use Docker. Write your settings to `.env` first if you need any (`MUSIC_DIR` and `BOOKS_DIR` are full paths; without them the server uses `music/` and `books/` here). Then:

1. Run `./server.sh install` once. It installs and starts the latest version.
2. Keep `./server.sh serve` running with the same account, after Docker starts. It checks for updates every hour and installs the ones you approve.

The programs that Frankenstein includes, and their licences, are listed in `LICENSES.txt`.
