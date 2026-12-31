# Keystone NVR

**Your cameras. Your recordings. Your control.**

Keystone NVR records your IP cameras on your own hardware. There is no cloud account, no subscription for home use and no charge per camera.

> **Public beta.** Keystone is in daily use on an eight-camera system, but this is an early public version. Please don't make it your only security measure.

## What it does

- **Records all day, every day**, and removes the oldest recordings when the disk fills up
- **Live view** of one camera or all of them, with sound where the camera has a microphone
- **Go to time:** pick a moment and watch several cameras side by side
- **Archive and export** for the clips you want to keep
- **Events** from Zigbee2MQTT door sensors, from Frigate, and from anything else that sends messages to your MQTT broker, if you use them
- **Users and groups:** decide who can see which cameras
- **Failure alerts** to a web address of your choice, such as Home Assistant
- Works in the browser on a **phone, tablet or computer**

Keystone does not recognise people or vehicles by itself. For that, connect it to [Frigate](https://frigate.video).

## What you need

- A 64-bit Intel or AMD computer or virtual machine with Linux and Docker. We tested Rocky Linux 9.8, 10.0 and 10.2 with Docker 29. There is no version for ARM, such as a Raspberry Pi
- 2 processor cores and 4 GB of memory: our own eight cameras run on that
- Disk space: about 6 GB per camera per day on average on our own system, and from less than 1 GB to 28 GB for a single camera. Yours depends on the camera settings
- Cameras with an RTSP stream, or HTTP MJPEG. H.264 video plays in the browser. H.265 video is recorded, but may not play in your browser; Keystone can convert it to H.264, which costs processor time

Cameras that only work through their maker's cloud, such as Ring, can't be used. Battery cameras usually can't either.

## Install

Follow the **[installation guide](docs/INSTALL-GITHUB.md)**: from an empty computer to the first recording, with HTTPS, updates, backup and restore.

Keep Keystone on your home network. **Don't open its ports on your router.** To watch from outside, use a VPN. A new installation uses HTTPS from the start.

## Known limits

<!-- known limits: the same words as in docs/INSTALL-GITHUB.md -->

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

## Privacy

Keystone doesn't send its maker anything: no footage, no usage data, no account. It connects only to what you enter yourself: your cameras, your MQTT broker, and the web addresses for failure alerts and the heartbeat. If you enter names instead of numbers, it asks your network's DNS for them. Keystone doesn't look for updates: Docker fetches those from GitHub when you ask, or every night if you add the separate updater from the guide.

You are responsible for using cameras lawfully. If they see beyond your own property, first read what the ICO says about cameras at home: [ico.org.uk/for-the-public](https://ico.org.uk/for-the-public/).

## Help and feedback

- **Something doesn't work, or you have an idea:** open an [issue](../../issues). Say which version you use, what you did and what happened.
- **Issues are public.** Never post passwords, camera addresses, support exports or pictures of people.
- **Security problem:** don't open an issue. See [SECURITY.md](SECURITY.md).

Keystone is made by one person in his spare time, so an answer can take a few days.

## Licence and price

**Free for home use. Business use needs a paid licence.** Rented property, shops, offices and other workplaces count as business. A business can try it free for 30 days. See [LICENSE.txt](LICENSE.txt), or write to contact@keystoneforge.uk.

Keystone is not open source. It contains open source software by others, including FFmpeg: [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES) has their licences. The source code of the GPL and LGPL parts is a file beside each [release](../../releases).

---

Keystone NVR, by [Keystone Forge](https://keystoneforge.uk)
