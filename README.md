<!-- DRAFT 1, 28 Dec 2026. Everything in [BRACKETS] must be filled in or checked before publishing. -->

# Keystone NVR

**Your cameras. Your recordings. Your control.**

Keystone NVR records your IP cameras on your own hardware. There is no cloud account, no subscription for home use and no charge per camera.

> **Public beta.** Keystone is in daily use on an eight-camera system, but this is an early public version. Please don't make it your only security measure.

[SCREENSHOTS: Live, Go to time, Events on a phone. Use demo cameras only]

## What it does

- **Records all day, every day**, and removes the oldest recordings when the disk fills up
- **Live view** of one camera or all of them, with sound where the camera has a microphone
- **Go to time:** pick a moment and watch several cameras side by side
- **Archive and export** for the clips you want to keep
- **Events** from door sensors (Zigbee2MQTT) and from Frigate, if you use them
- **Users and groups:** decide who can see which cameras
- **Failure alerts** to a web address of your choice, such as Home Assistant
- Works in the browser on a **phone, tablet or computer**

Keystone does not recognise people or vehicles by itself. For that, connect it to [Frigate](https://frigate.video).

## What you need

- A 64-bit Linux computer or virtual machine with Docker [CHECK: tested distributions, Docker version, Intel/AMD only?]
- 2 processor cores and 4 GB of memory is a comfortable start for a few cameras
- Disk space: roughly 5 to 6 GB per camera per day on our test system. Yours depends on the camera settings
- Cameras with an RTSP stream, or HTTP MJPEG. [CHECK: H.264 / H.265 support per browser]

Cameras that only work through their maker's cloud, such as Ring, can't be used. Battery cameras usually can't either.

## Install

[INSTALL STEPS: from DEPLOYMENT.md, once the GitHub download exists and has been tested on a clean machine]

Keep Keystone on your home network. **Don't open its port on your router.** To watch from outside, use a VPN. Use HTTPS if other people share your network: see [HTTPS GUIDE].

## Known limits

- **A power cut loses the recording in progress**, up to 15 minutes per camera. Finished recordings are kept. A small UPS avoids this.
- If a camera keeps sending the same frozen picture, Keystone doesn't notice.
- If the recordings disk is disconnected and connected again, Keystone needs a restart. It tells you so.
- If the clock jumps far ahead and you have set a maximum age, older recordings are removed.
- Backups can only be restored into the same version. [CHECK: planned to be fixed before the beta]
- We have tested with eight cameras at most.

## Privacy

Keystone doesn't send us anything: no footage, no usage data, no account. It connects only to your cameras and to services you set up yourself. [CHECK against the code before publishing]

You are responsible for using cameras lawfully. If they see beyond your own property, read the [ICO's advice on home CCTV](https://ico.org.uk) first. [CHECK: link to the exact page]

## Help and feedback

- **Something doesn't work, or you have an idea:** open an [issue](../../issues). Say which version you use, what you did and what happened.
- **Issues are public.** Never post passwords, camera addresses, support exports or pictures of people.
- **Security problem:** don't open an issue. See [SECURITY.md](SECURITY.md).

Keystone is made by one person in his spare time, so an answer can take a few days.

## Licence and price

**Free for home use. Business use needs a paid licence.** Rented property, shops, offices and other workplaces count as business. A business can try it free for 30 days. See [LICENSE.txt](LICENSE.txt), or write to contact@keystoneforge.uk.

Keystone is not open source. It contains open source software by others, including FFmpeg: see [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES) for their licences and how to get their source code.

## Support Keystone

If Keystone is useful to you, you can [support its development]([KO-FI LINK]). It's entirely optional, and no feature depends on it.

---

Keystone NVR, by [Keystone Forge](https://keystoneforge.uk)
