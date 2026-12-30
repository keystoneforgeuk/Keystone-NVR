# Keystone NVR from GitHub, on Rocky Linux 9

For an empty computer or virtual machine that does nothing else. New versions install themselves at night. Copy the
commands block by block, as a user who may use `sudo`. Words in CAPITALS and every address `192.0.2.…` are examples: fill in your own.

The system disk needs 20 GB, at least 8 of them free: `df -h /var`.

**A Hyper-V machine (Server 2012 R2)?** Generation 2, Secure Boot off, an *external* virtual switch, 4 GB of fixed memory (no
dynamic memory), 2 processors, a second virtual disk for the recordings, and Automatic Start Action "Always start".

## 1. The computer

A fixed address (or reserve one in your router), the right time, and your time zone:

```bash
nmcli -t -f NAME,DEVICE connection show --active
sudo timedatectl set-timezone Europe/London; sudo systemctl enable --now chronyd; timedatectl   # "synchronized: yes"
```

```bash
sudo nmcli connection modify "CONNECTION-NAME" ipv4.method manual ipv4.addresses 192.0.2.20/24 ipv4.gateway 192.0.2.1 ipv4.dns 192.0.2.1
sudo nmcli connection up "CONNECTION-NAME"        # over SSH you now sign in at the new address
```

Docker, and one fix without which containers start slower and slower on Rocky:

```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
printf '[keyfile]\nunmanaged-devices=interface-name:veth*\n' | sudo tee /etc/NetworkManager/conf.d/90-docker-veth-unmanaged.conf
sudo nmcli general reload conf
sudo systemctl enable --now docker
```

**Only for your home network.** Docker opens ports 80 and 443 by itself, past the firewall of Rocky. Never forward them in your router;
from outside use a VPN. To refuse other networks on this computer too:

```bash
NET=192.0.2.0/24; DEV=$(ip -4 route show default | awk '{print $5; exit}')
sudo firewall-cmd --permanent --direct --add-chain ipv4 filter DOCKER-USER
sudo firewall-cmd --permanent --direct --add-rule ipv4 filter DOCKER-USER 0 -i "$DEV" -m conntrack --ctstate NEW ! -s "$NET" -j DROP
sudo firewall-cmd --reload && sudo systemctl restart docker
```

## 2. A disk for the recordings (optional, advised)

Find it: the right size, and *nothing* under FSTYPE and MOUNTPOINTS.

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINTS
```

> **The next command erases the whole disk.** Check the name twice. `mkfs.xfs` refuses a disk that has something on it: then stop and look, never add `-f`.

```bash
sudo mkfs.xfs /dev/DISK
```

```bash
sudo mkdir -p /mnt/keystone
echo "UUID=$(sudo blkid -s UUID -o value /dev/DISK) /mnt/keystone xfs defaults,nofail 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount /mnt/keystone && findmnt /mnt/keystone
```

## 3. Keystone

The image is private. On GitHub make a *classic* token (Settings, Developer settings, Tokens) with only **read:packages**. The
command asks for it, so it does not get into your shell history. Only root can read where it is kept.

```bash
sudo docker login ghcr.io -u YOUR-GITHUB-NAME
sudo mkdir -p /opt/keystone-nvr && cd /opt/keystone-nvr
sudo docker run --rm --entrypoint tar ghcr.io/keystoneforgeuk/keystone-nvr:latest -C /usr/share/keystone/github -c . | sudo tar -x --no-same-owner
sudo cp -n .env.example .env && sudo vi .env
```

Fill in `KEYSTONE_ADDRESS` (such as `192.0.2.20`), `TZ`, and with a disk of its own `KEYSTONE_RECORDINGS_DISK=/mnt/keystone`. Then:

```bash
sudo docker compose up -d && sleep 40 && sudo docker compose ps      # nvr: "healthy"
sudo cat secrets/web/admin-bootstrap-password
```

## 4. First use

1. Open `https://192.0.2.20`. The browser warns, because your own Keystone made the certificate. Go on, and sign in as `admin` with
   the password from above. Change it under **Your account**.
2. **Trust the certificate:** Your account, "How to trust it". Needed for Safari (iPhone, iPad, Mac), or recordings do not play; optional in Chrome.
3. **Settings, Cameras:** add a camera. Its picture appears on the Dashboard within a minute.
4. After 20 minutes it is in **Recordings**: play it. `sudo ls -l /mnt/keystone/recordings` (or `recordings`) shows the files.
5. `sudo reboot`, and look again: Live plays and new recordings appear. Settings, System has **Failure alerts**; turn them on.

## 5. Later

All commands in `/opt/keystone-nvr`.

| What | How |
|---|---|
| What did the updater do? | `sudo docker compose logs watchtower`. It looks at 04:00 and replaces only Keystone; about half a minute is not recorded. |
| Update now | `sudo docker compose pull nvr && sudo docker compose up -d` |
| Back to the version before | In `.env`: `KEYSTONE_IMAGE=ghcr.io/keystoneforgeuk/keystone-nvr:vX.Y.Z`, then `sudo docker compose up -d`. It stays there until you write `:latest` again. This needs internet and a valid token (see below). |
| A new version does not start | The updater does not go back by itself, and nothing is recorded until a corrected version comes. Do the line above. Failure alerts with a heartbeat tell you. |
| New versions earlier | In `.env`: `KEYSTONE_IMAGE=ghcr.io/keystoneforgeuk/keystone-nvr:next`, then `sudo docker compose up -d`. `:latest` follows when `:next` has proved itself. |
| Something is wrong | Settings, System, **Create support export**, and send that file. It holds no passwords, camera addresses, user names or pictures. |
| Remove old images | `sudo docker image prune -a --filter label=org.opencontainers.image.title="Keystone NVR"`. At 3 GB of images (about ten versions) the updates stop until you do. |
| Forgotten password | `sudo mkdir -p bin && sudo docker compose cp nvr:/usr/share/keystone/reset-management-password bin/ && sudo bin/reset-management-password`. Does the page say "Sign-in is closed"? It shows the command to use. |
| The token ended | Recording goes on, only updates stop. Make a new one and run `sudo docker login ghcr.io -u YOUR-GITHUB-NAME` again. |
| The recordings disk is missing | Keystone does not start and writes nothing to the system disk. Mount the disk; it starts by itself within a minute or two. |
| No HTTPS | In `.env` take the `#` before `COMPOSE_FILE` away, then `sudo docker compose up -d` and open `http://`. Everybody signs in again. |
