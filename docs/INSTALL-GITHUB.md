# Keystone NVR from GitHub, on Rocky Linux 9

For an empty computer or virtual machine that does nothing else. New versions come when you ask for them, or by themselves at
night if you add section 6. Copy the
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

> **This also shuts out a VPN**, and every other network in your house (a guest or camera network from which people watch). Their addresses are
> not those of your home network. Write every network that may come in on the line `for NET in`, with a space between them. A VPN on your router
> often has a network such as `10.8.0.0/24`; its settings show which.

```bash
DEV=$(ip -4 route show default | awk '{print $5; exit}')
sudo firewall-cmd --permanent --direct --add-chain ipv4 filter DOCKER-USER
sudo firewall-cmd --permanent --direct --remove-rules ipv4 filter DOCKER-USER     # the rule of an earlier guide, if it is there
for NET in 192.0.2.0/24; do sudo firewall-cmd --permanent --direct --add-rule ipv4 filter DOCKER-USER 0 -i "$DEV" -s "$NET" -j RETURN; done
sudo firewall-cmd --permanent --direct --add-rule ipv4 filter DOCKER-USER 10 -i "$DEV" -m conntrack --ctstate NEW -j DROP
sudo firewall-cmd --reload && sudo systemctl restart docker
```

Another network later, for example the VPN: the same block again, with both on the line: `for NET in 192.0.2.0/24 10.8.0.0/24; do`. Restarting
Docker stops the recording for about half a minute.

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
sudo sed -i '/^  # Looks once a night/,$d' compose.yml     # 0.9.6 brought an updater along; this takes it out (section 6)
sudo cp -n .env.example .env && sudo vi .env
```

Fill in `KEYSTONE_ADDRESS`, `TZ`, and with a disk of its own `KEYSTONE_RECORDINGS_DISK=/mnt/keystone`.

> **`KEYSTONE_ADDRESS`: decide now on every address and name that people will type**, such as `192.0.2.20,nvr.lan`. The certificate is made for
> exactly these. Another name later means a new authority, and **every phone and computer must trust the certificate again**. 0.9.6 needs a name with a dot
> (`nvr.lan`, not `nvr`; it leaves a short one out). A name only works when the DNS of your network, usually the router, knows it: check with `getent hosts nvr.lan`.


Then:

```bash
sudo docker compose up -d && sleep 40 && sudo docker compose ps      # nvr: "healthy"
sudo cat secrets/web/admin-bootstrap-password
```

## 4. First use

1. Open `https://192.0.2.20`. The browser warns, because your own Keystone made the certificate. Go on, and sign in as `admin` with
   the password from above. Change it under **Your account**.
2. **Trust the certificate:** Your account, "How to trust it". Needed for Safari (iPhone, iPad, Mac), or recordings do not play; optional in Chrome.
3. **Settings, Cameras:** add a camera. Its picture appears on the Dashboard within a minute. **0.9.6 may call a new camera "failed" for up to 15
   minutes**, until its first recording is finished. It does record in that time; look at Live, and wait.
4. After 20 minutes it is in **Recordings**: play it. `sudo ls -l /mnt/keystone/recordings` (or `recordings`) shows the files.
5. `sudo reboot`, and look again: Live plays and new recordings appear. Settings, System has **Failure alerts**; turn them on.

## 5. Later

All commands in `/opt/keystone-nvr`.

| What | How |
|---|---|
| Update, by hand | `sudo docker compose pull nvr && sudo docker compose up -d`. This always works, with or without section 6; about half a minute is not recorded. |
| Back to the version before | In `.env`: `KEYSTONE_IMAGE=ghcr.io/keystoneforgeuk/keystone-nvr:vX.Y.Z`, then `sudo docker compose up -d`. It stays there until you write `:latest` again. This needs internet and a valid token (see below). |
| A new version does not start | Nothing goes back by itself, and nothing is recorded until a corrected version comes. Do the line above. Failure alerts with a heartbeat tell you. |
| New versions earlier | In `.env`: `KEYSTONE_IMAGE=ghcr.io/keystoneforgeuk/keystone-nvr:next`, then `sudo docker compose up -d`. `:latest` follows when `:next` has proved itself. |
| Something is wrong | Settings, System, **Create support export**, and send that file. It holds no passwords, camera addresses, user names or pictures. |
| Remove old images | `sudo docker image prune -a --filter label=org.opencontainers.image.title="Keystone NVR"`. With section 6 the updates stop at 3 GB of images (about ten versions) until you do. |
| Forgotten password | `sudo mkdir -p bin && sudo docker compose cp nvr:/usr/share/keystone/reset-management-password bin/ && sudo bin/reset-management-password`. Does the page say "Sign-in is closed"? It shows the command to use. |
| The token ended | Recording goes on, only updates stop. Make a new one and run `sudo docker login ghcr.io -u YOUR-GITHUB-NAME` again. |
| The recordings disk is missing | Keystone does not start and writes nothing to the system disk. Mount the disk; it starts by itself within a minute or two. |
| No HTTPS | In `.env` take the `#` before `COMPOSE_FILE` away, then `sudo docker compose up -d` and open `http://`. Everybody signs in again. |

## 6. Updates at night (optional)

Keystone does not update itself. Watchtower can do it: a separate program that looks for a newer image and replaces the container. Use the maintained
one, `nickfedor/watchtower`; the original `containrrr/watchtower` is archived. It gets a folder and a compose file of its own.

> **Never two Watchtowers on one computer:** they replace the same container at the same time, or remove each other. Does this show one already? Then do not add
> this one; make sure that yours has the five settings explained below.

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
      DOCKER_CONFIG: /login
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /root/.docker:/login:ro
    security_opt: ["label:disable", "no-new-privileges:true"]
    cap_drop: [ALL]
    read_only: true
    logging: {driver: json-file, options: {max-size: 5m, max-file: "2"}}
EOF
echo "TZ=$(timedatectl show -p Timezone --value)" | sudo tee .env
sudo docker compose up -d && sudo docker compose logs
```

What these are for:

| Setting | Why |
|---|---|
| `WATCHTOWER_LABEL_ENABLE` | It only touches containers that carry the label `com.centurylinklabs.watchtower.enable=true`. Keystone has it; your other containers stay as they are. |
| `WATCHTOWER_TIMEOUT: 60s` | Keystone gets the time to close its recordings. With the usual 10 seconds you can lose the last quarter of an hour of a camera. |
| `/root/.docker` and `DOCKER_CONFIG` | While the image is private, it needs what `sudo docker login ghcr.io` wrote. |
| `label:disable` | SELinux keeps containers away from Docker; this one exception is only for this container. |
| `TZ` and `WATCHTOWER_SCHEDULE` | Second, minute, hour: 04:00 in your own time zone. |
| `WATCHTOWER_INCLUDE_RESTARTING` | A corrected version also reaches a Keystone that does not start. |

What it did: `cd /opt/watchtower && sudo docker compose logs`.

**Another time for one update**, for example today at 14:30, and then back to 04:00:

```bash
cd /opt/watchtower
echo 'WATCHTOWER_SCHEDULE=0 30 14 * * *' | sudo tee -a .env && sudo docker compose up -d
```

```bash
cd /opt/watchtower
sudo sed -i '/^WATCHTOWER_SCHEDULE=/d' .env && sudo docker compose up -d
```

Forget the second block and it looks at 14:30 every day. **To do without it again:** `cd /opt/watchtower && sudo docker compose down`, and update by hand (section 5).

## 7. You installed 0.9.6 before 31 December 2026: take the updater out of Keystone's files

`compose.yml` of 0.9.6 had Watchtower in it. Everything goes on working as it is, but Keystone's files now hold only Keystone. Recording goes on during these steps.

1. Stop and remove only the updater, then take it out of the file (a copy stays as `compose.yml.before`):

   ```bash
   cd /opt/keystone-nvr
   sudo docker compose rm --stop --force watchtower
   sudo sed -i.before '/^  # Looks once a night/,$d' compose.yml
   ```

2. Check. The first command shows only `nvr`; the second must not start Keystone anew (it says "Running"):

   ```bash
   sudo docker compose config --services
   sudo docker compose up -d
   ```

3. In `.env`, lines that begin with `WATCHTOWER_` do nothing any more; take them out if you like.
4. Do you want updates at night? Do section 6 now. If not: update by hand (section 5). **Until you do one of these, no new version comes.**
