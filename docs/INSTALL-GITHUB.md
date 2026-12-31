# Installing Keystone NVR

From an empty Linux computer with Docker to the first recording. Copy the commands block by block, as a user who may use `sudo`. Words in
CAPITALS and every address `192.0.2.…` are examples: fill in your own.

**Tested on** Rocky Linux 9.8, 10.0 and 10.2, 64-bit Intel/AMD, with Docker 29 and Docker Compose 5. SELinux was off on these computers. Other
systems may work, but we have not tried them. There is no version for ARM, such as a Raspberry Pi.

1. [The computer](#1-the-computer)
2. [A disk for the recordings](#2-a-disk-for-the-recordings-optional-advised)
3. [Keystone](#3-keystone)
4. [First use](#4-first-use)
5. [HTTPS](#5-https)
6. [Updates](#6-updates)
7. [Updates at night](#7-updates-at-night-optional)
8. [Backup and restore](#8-backup-and-restore)
9. [When something is wrong](#9-when-something-is-wrong)
10. [Slow starts on Rocky, RHEL and Fedora](#10-slow-starts-on-rocky-rhel-and-fedora)
11. [Known limits](#11-known-limits)

> **Only for your home network.** Never forward Keystone's ports in your router. To watch from outside, use a VPN.

## 1. The computer

It needs a fixed address: reserve one in your router. The system disk needs 20 GB, at least 8 of them free (`df -h /var`). Two processor cores
and 4 GB of memory are enough for our own eight cameras.

The right time matters for recordings. Set your time zone, and check that the last command says "synchronized: yes":

```bash
sudo timedatectl set-timezone Europe/London
timedatectl
```

You have Docker with Compose already? `sudo docker compose version` must say 2.24 or later, and you need `tar`, which a small Rocky Linux doesn't have:
`sudo dnf -y install tar`. No Docker yet? Then, on Rocky Linux:

```bash
sudo dnf -y install tar xfsprogs dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

Does this computer run firewalld (`systemctl is-active firewalld` says "active")? Then do [section 10](#10-slow-starts-on-rocky-rhel-and-fedora) now.

## 2. A disk for the recordings (optional, advised)

Without a disk of their own, the recordings go on the system disk. Find the new disk: the right size, and *nothing* under FSTYPE and MOUNTPOINTS.

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINTS
```

> **The next command erases the whole disk.** Check the name twice. `mkfs.xfs` refuses a disk that has something on it: then stop and look, never add `-f`.

```bash
sudo mkfs.xfs /dev/DISK
```

```bash
sudo mkdir -p /mnt/keystone
DISK_ID=$(sudo blkid -s UUID -o value /dev/DISK)
if [ -z "$DISK_ID" ]; then echo "No such disk, or not formatted: nothing was changed"
elif grep -q " /mnt/keystone " /etc/fstab; then echo "/etc/fstab has a line for /mnt/keystone already: nothing was changed"
else echo "UUID=$DISK_ID /mnt/keystone xfs defaults,nofail 0 0" | sudo tee -a /etc/fstab; fi
sudo systemctl daemon-reload; sudo mount /mnt/keystone; findmnt /mnt/keystone
```

The last line must show your disk. Does it show nothing? Then stop here; the recordings would go on the system disk.

## 3. Keystone

The files come out of the image itself, so they always fit it:

```bash
sudo mkdir -p /opt/keystone-nvr && cd /opt/keystone-nvr
sudo docker run --rm --entrypoint tar ghcr.io/keystoneforgeuk/keystone-nvr:latest -C /usr/share/keystone/github -c . | sudo tar -x --no-same-owner
sudo cp -n .env.example .env
```

> **Decide now on every address and name that people will type**, such as `192.0.2.20,nvr.lan`. The certificate is made for exactly these. Another
> address or name later means that **every phone and computer must trust the certificate again**. A name only works when the DNS of your network, usually the
> router, knows it: check with `getent hosts nvr.lan`.

Fill in the address and your time zone:

```bash
sudo sed -i 's|^KEYSTONE_ADDRESS=.*|KEYSTONE_ADDRESS=192.0.2.20|; s|^TZ=.*|TZ=Europe/London|' .env
```

Only with a disk from section 2:

```bash
sudo sed -i 's|^KEYSTONE_RECORDINGS_DISK=.*|KEYSTONE_RECORDINGS_DISK=/mnt/keystone|' .env
```

Start it. The first command waits until Keystone is healthy; the second shows the first password:

```bash
sudo docker compose up -d --wait
sudo cat secrets/web/admin-bootstrap-password
```

Are ports 443 or 80 in use already? See ["Other ports"](#other-ports).

## 4. First use

1. Open `https://192.0.2.20`. The browser warns, because your own Keystone made the certificate and not a company. Go on, and sign in as `admin` with
   the password from above. Change it under **Your account**.
2. **Trust the certificate** on each device ([section 5](#5-https)). Safari plays no recordings without it.
3. **Settings, Cameras:** add a camera. Give Keystone its own view-only user on the camera. The picture appears on the Dashboard within a minute. The
   camera says "Recording, first file in progress" until its first recording is finished, up to 15 minutes.
4. After 20 minutes the recording is in **Recordings**: play it. `sudo ls -l recordings` shows the files, or `sudo ls -l /mnt/keystone/recordings`
   with a disk of its own.
5. Restart the computer (`sudo reboot`) and look again: Live plays, and new recordings appear.
6. **Settings, System, Failure alerts:** turn them on. Keystone then sends a message to a web address of your choice, such as Home Assistant, when
   recording fails.

## 5. HTTPS

A new Keystone uses HTTPS from the start: port 443 has the pages, and port 80 only sends the browser there. Keystone makes its own certificate, for the
addresses in `KEYSTONE_ADDRESS`, and renews it by itself, without internet. The connection is encrypted from the first visit. The browser
warns until the device trusts the certificate.

### Trusting the certificate

Once for each device, about a minute. **Safari needs it** to play recordings. In Chrome everything works without it; trusting only takes the warning away.

Open Keystone on that device, sign in, and go to **Your account, How to trust it**. Press "Download the certificate to trust". We have done
this on an iPhone and an iPad; the steps for the other devices are not tried yet.

- **iPhone and iPad:** do this in Safari, and tap Allow. In the Settings app: Profile Downloaded, Install. Then Settings, General, About, Certificate Trust
  Settings: turn on "Keystone NVR …". Close Safari and open Keystone again.
- **Android:** in Settings, search for "CA certificate". Choose CA certificate, Install anyway, and the file. Android then says that the network may be
  monitored: it says that for every certificate you add yourself.
- **Windows:** open the file, Install Certificate, Current User, "Place all certificates in the following store", Trusted Root Certification Authorities.
  Close the browser and open it again.
- **Mac:** open the file; it goes into Keychain Access, login. Double-click "Keystone NVR …", open Trust, and choose Always Trust. Close the
  browser and open it again.
- **Firefox on a computer:** Settings, Privacy & Security, View Certificates, Authorities, Import. Tick "Trust this CA to identify websites".

What you trust can only vouch for the addresses of your own Keystone, not for a bank or any other site. The file holds no secret.

### Your own certificate

It always goes before Keystone's own. Put in the full chain (your certificate, followed by those between) and the private key without a password:

```bash
cd /opt/keystone-nvr
sudo install -o 10001 -g 10001 -m 0600 /path/to/fullchain.pem secrets/https/own/certificate.pem
sudo install -o 10001 -g 10001 -m 0600 /path/to/privkey.pem secrets/https/own/private-key.pem
```

Keystone uses it within a minute, without a restart; the same goes for a renewed one. Settings, System shows which certificate is in use. When the key does
not belong to it, Keystone uses its own and says what is wrong. Take the two files away to go back.

### Other ports

```bash
cd /opt/keystone-nvr
sudo sed -i 's|^WEB_PORT=.*|WEB_PORT=8443|; s|^KEYSTONE_HTTP_PORT=.*|KEYSTONE_HTTP_PORT=8080|' .env
sudo docker compose up -d --wait
```

The address is then `https://192.0.2.20:8443`.

### Behind a reverse proxy

For a web server of your own on this computer, which has a certificate that every device knows already. Put your own name in place of
`nvr.example.com`, here and in the `Caddyfile`. Keystone then speaks plain HTTP, on one port that only
this computer can reach, and refuses every request that did not come to the proxy over HTTPS:

```bash
cd /opt/keystone-nvr
sudo tee compose.override.yml >/dev/null <<'EOF'
services:
  nvr:
    environment:
      KEYSTONE_WEB_MODE: proxy
      KEYSTONE_TRUST_PROXY_HEADERS: "1"
    ports: !override
      - "127.0.0.1:8088:8080"
EOF
echo 'KEYSTONE_ALLOWED_HOSTS=nvr.example.com' | sudo tee -a .env
sudo docker compose up -d --wait
```

For Caddy, this is the whole `Caddyfile`. Caddy can get a public certificate by itself when the name is your own domain and Caddy can prove that; its
documentation says how. We tested this file with a certificate that Caddy made itself, not with a public one.

```text
nvr.example.com {
	reverse_proxy 127.0.0.1:8088 {
		header_up X-Forwarded-Proto "https"
		transport http {
			response_header_timeout 75s
		}
	}
}
```

Another proxy works too if it keeps the `Host` header, *sets* `X-Forwarded-Proto` to `https`, passes `Range` on, does not cache, and waits at least 75
seconds for an answer. To go back: delete `compose.override.yml` and the line `KEYSTONE_ALLOWED_HOSTS`, and run `sudo docker compose up -d --wait`.

### Without HTTPS

**Anybody who can listen on your network can then read passwords.** Do it only on a network that you trust.

```bash
cd /opt/keystone-nvr
sudo sed -i 's|^# COMPOSE_FILE=|COMPOSE_FILE=|' .env
sudo docker compose up -d --wait
```

Open `http://192.0.2.20`. HTTPS again:

```bash
cd /opt/keystone-nvr
sudo sed -i 's|^COMPOSE_FILE=|# COMPOSE_FILE=|' .env
sudo docker compose up -d --wait
```

Everybody signs in again after each change. Devices that trusted the certificate still do.

## 6. Updates

Keystone never updates itself. By hand:

```bash
cd /opt/keystone-nvr
sudo docker compose pull nvr
sudo docker compose up -d --wait
```

**What is kept:** recordings, the archive, events, cameras with their passwords, users, settings and the certificate. People who chose to stay signed in stay signed
in. **What is not recorded:** the seconds in which Keystone restarts, about 10 in our tests. The recording in progress is closed properly first. Before
the new version starts for the first time, Keystone makes a configuration backup that carries the old version's number, without the settings for events.

### If an update fails

The second command then ends with "is unhealthy", and the pages may not open. We tried this with versions that were broken on purpose, with Docker Compose 5.
Does the command still wait after two minutes? Press Ctrl+C and go on with step 1.

**While Keystone doesn't start, nothing is recorded.** Your recordings, cameras, users and settings stay on the disk. Going back to an earlier version isn't
supported.

1. Look at what it says. "Restarting" means that Keystone tries again and again and doesn't get started:

   ```bash
   cd /opt/keystone-nvr
   sudo docker compose ps -a
   sudo docker compose logs --tail 50 nvr
   ```

   Does the log name something on your computer, such as a recordings disk that is not mounted? Put that right; Keystone then starts by itself.
2. Otherwise run the update again when there is a corrected version. In our test that was all it took, and recording went on.
3. Tell us: open an [issue](https://github.com/keystoneforgeuk/Keystone-NVR/issues) with the version and what the log says. This puts the log in a file in your own folder:

   ```bash
   cd /opt/keystone-nvr
   sudo docker compose logs --no-color nvr > ~/keystone-log.txt
   ```

   Issues are public, and the log can hold the names of your cameras and addresses in your network. Read it, and take those out first.
4. A **support export** can only be made while Keystone runs: in Settings, System, or, when the pages don't open, with the command below. It doesn't work
   while Keystone keeps restarting; the log is then all there is.

   ```bash
   cd /opt/keystone-nvr
   sudo docker compose exec nvr keystone-support-export
   ```

   It shows where the file is. Keystone deletes it after an hour. Don't post it in public: the names of your cameras are in it.

## 7. Updates at night (optional)

Watchtower can do the update: a separate program, not part of Keystone, that looks for a newer image and replaces the container. Use the maintained
one, `nickfedor/watchtower`; the original `containrrr/watchtower` is archived. It gets a folder and a compose file of its own.

> **You give Watchtower full control of this computer.** It needs `docker.sock`, and whoever controls Docker can do everything that root can. The safer
> way is to update by hand ([section 6](#6-updates)).

> **Never two Watchtowers on one computer:** they get in each other's way. Does this show one already? Then do not add this one; make sure that yours has the
> settings explained below.

```bash
sudo docker ps -a | grep -i watchtower
```

```bash
sudo mkdir -p /opt/watchtower && cd /opt/watchtower
sudo tee compose.yml >/dev/null <<'EOF'
name: watchtower
services:
  watchtower:
    image: nickfedor/watchtower:1.26.0@sha256:d73802645e00afd97d38318b2405879a1f6b44824f415bc72ffa03c06c8b1d05
    restart: unless-stopped
    environment:
      TZ: "${TZ:?fill in your time zone in .env}"
      WATCHTOWER_SCHEDULE: "${WATCHTOWER_SCHEDULE:-0 0 4 * * *}"
      WATCHTOWER_LABEL_ENABLE: "true"
      WATCHTOWER_TIMEOUT: 60s
      WATCHTOWER_INCLUDE_RESTARTING: "true"
      WATCHTOWER_DISK_SPACE_MAX: "${WATCHTOWER_DISK_SPACE_MAX:-3GB}"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    security_opt: ["label:disable", "no-new-privileges:true"]
    cap_drop: [ALL]
    read_only: true
    logging: {driver: json-file, options: {max-size: 5m, max-file: "2"}}
EOF
[ -e .env ] || echo "TZ=$(timedatectl show -p Timezone --value)" | sudo tee .env
sudo docker compose up -d && sudo docker compose logs
```

| Setting | Why |
|---|---|
| `WATCHTOWER_LABEL_ENABLE` | It only touches containers with the label `com.centurylinklabs.watchtower.enable=true`. Keystone has it; your other containers stay as they are. |
| `WATCHTOWER_TIMEOUT: 60s` | Keystone gets the time to close its recordings. With the usual 10 seconds you can lose the last quarter of an hour of a camera. |
| `TZ` and `WATCHTOWER_SCHEDULE` | Second, minute, hour: 04:00 in your own time zone. |
| `WATCHTOWER_INCLUDE_RESTARTING` | A corrected version also reaches a Keystone that does not start. |
| `WATCHTOWER_DISK_SPACE_MAX` | It stops updating when all images together take 3 GB. Section 9 shows how to remove old ones. |

A new version that does not start is **not** put back by itself, and nothing is recorded until a corrected version comes: see [If an update fails](#if-an-update-fails). Failure alerts
with a heartbeat tell you. To do without Watchtower again: `cd /opt/watchtower && sudo docker compose down`.

## 8. Backup and restore

Keystone backs up its **configuration**, not your recordings.

| In the backup | Not in the backup |
|---|---|
| The cameras and their settings | Camera passwords |
| Users (passwords only as hashes), groups, and who may see which camera | Recordings, the archive, and the events themselves |
| Event sensors and the broker's address | The broker's password |
| Which camera each archived recording belongs to | The addresses for failure alerts and the heartbeat |
| | The limits for recordings (disk space and maximum age), and the file `.env` |
| | The certificate and its keys |

**When:** every night after 02:00 in your time zone, at the first start of another version, and when you press **Create configuration backup** in Settings,
System. The one at the first start of another version holds **no event settings at all** (sensors, broker, Frigate); after
restoring that one, check them and enter what is missing. The other two hold them. **How many:** the newest 14; you can choose from 1 to 365. **Where:** `/opt/keystone-nvr/backups/configuration`, on the same computer, so download
one now and then and keep it somewhere else. Keep it private: it holds your users and camera addresses.

**Restoring:** Settings, System, Available restore points, **Restore**. It asks for your own password. A backup can be restored into the same version or a
later one. A backup made by a newer version is refused, and Keystone tells you to update first. Recordings are not touched. Afterwards people may
have to sign in again.

**On a new computer:**

1. Install Keystone as in sections 1 to 3, and sign in as `admin` with its first password.
2. Take the newest backup that was made at night or by you, copy it to the new computer, and put it in place without changing its name:

   ```bash
   sudo install -o 10001 -g 10001 -m 0600 config-*.tar.gz /opt/keystone-nvr/backups/configuration/
   ```

3. Open Settings, System again, and restore it. From now on the users and passwords of the backup count.
4. Enter again what is not in it: **the password of each camera** (Keystone names the cameras), the broker's password, the addresses for failure alerts and the
   heartbeat, and the limits for recordings.
5. Each device must trust the new certificate. You still have the old computer, and the address stays the same? Then copy the folder
   `/opt/keystone-nvr/secrets/https` from it as root, with owner and rights (`sudo cp -a`), and restart Keystone: no device notices the change.

## 9. When something is wrong

All commands in `/opt/keystone-nvr`.

| What | How |
|---|---|
| What does Keystone say? | `sudo docker compose ps` and `sudo docker compose logs --tail 50 nvr`; in the pages: Diagnostics |
| Forgotten password | `sudo mkdir -p bin && sudo docker compose cp nvr:/usr/share/keystone/reset-management-password bin/ && sudo bin/reset-management-password`. Does the page say "Sign-in is closed"? It shows the command to use. |
| Another device can't open the page | Try `https://` and the address in full. A firewall on this computer may be in the way: `sudo firewall-cmd --permanent --add-port=443/tcp --add-port=80/tcp && sudo firewall-cmd --reload`. With other ports in `.env`, use those. |
| The recordings disk is missing at the start | Keystone does not start and writes nothing to the system disk. Mount the disk; Keystone starts by itself within a minute or two. |
| Remove old images | `sudo docker image prune -a --filter label=org.opencontainers.image.title="Keystone NVR"`. This removes every Keystone image except the one in use. |
| You want to ask for help | Settings, System, **Create support export**. It holds no passwords, camera addresses, user names or pictures. The names of your cameras are in it, so don't post it in public. |

## 10. Slow starts on Rocky, RHEL and Fedora

Do this when the computer runs **both firewalld and NetworkManager**. NetworkManager then puts the network of every container that starts into firewalld and
never takes it out. After many starts firewalld uses a whole processor core, and starting Keystone takes minutes, in which nothing is recorded.
We found and cured this on Rocky Linux 10.2. RHEL and Fedora use the same two programs, but we have not tested there.

**Do you have it?** This names what was left behind. No line that starts with "left over" means no problem yet:

```bash
for i in $(sudo firewall-cmd --list-interfaces); do ip link show "$i" >/dev/null 2>&1 || echo "left over: $i"; done
```

**The fix**, once for each computer. It leaves the networks of containers to Docker, and then clears what was left behind:

```bash
printf '[keyfile]\nunmanaged-devices=interface-name:veth*\n' | sudo tee /etc/NetworkManager/conf.d/90-docker-veth-unmanaged.conf
sudo nmcli general reload conf
sudo systemctl restart firewalld
```

Your own firewall rules stay if they are permanent, and Docker puts its own rules back by itself. Keystone goes on recording.

**To undo it:**

```bash
sudo rm /etc/NetworkManager/conf.d/90-docker-veth-unmanaged.conf
sudo nmcli general reload conf
```

## 11. Known limits

<!-- known limits: the same words as in README.md -->

- **A power cut loses the recording in progress**, up to 15 minutes per camera. Finished recordings are kept. A small UPS avoids this.
- **A recordings disk that is disconnected and connected again** needs a restart of Keystone. Keystone says so.
- **A frozen picture isn't noticed.** If a camera keeps sending the same picture, Keystone counts it as working.
- **A clock that jumps far ahead** removes older recordings if you have set a maximum age. No maximum age is set by default.
- **"Watch only" stops downloads in Keystone, not a screen recording.** Whoever can watch can also film the screen.
- **Labels come from Frigate and can be wrong:** a cat may be called a dog.
- **An address or name added later** means that every device must trust the certificate again.
- **Your own MQTT sensors log at most 100 events an hour each, and 500 an hour together.** Doors and doorbells that send little are still logged when the others are over that limit.
- **Safari plays recordings only after the device trusts Keystone's certificate.** Live works without that.
- **A configuration backup can be restored into the same version or a later one, not into an older one.** Going back to an earlier version of Keystone isn't supported.
- We have tested with eight cameras at most.
- **The installation guide wasn't tested on an empty Rocky Linux machine with SELinux enforcing.**
