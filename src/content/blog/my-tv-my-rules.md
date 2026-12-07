---
title: 'My TV, My Rules: Rooting a Samsung Q8F to Get My Home Screen Back'
description: 'A Tizen 9 love story, a Tizen 10 breakup, and a debug menu with the input validation of a 2003 guestbook.'
pubDate: 2026-12-07
heroImage: './sofaslate-carousel.png'
---

## TL;DR

- On Tizen 9, CleanFrame was my Home app. The physical Home button opened it, and a cold boot brought it back. It was exactly what I wanted from a TV.
- Samsung’s Tizen 10 update removed the app and reset the Home/startup assignment. The app still installs and launches; the system assignment is what changed.
- The old SDK-side workaround was closed. An app-context attempt to set Home returned `-13`.
- I got a transient root shell through the TV’s debug menu (`hyperuart_vddebugmenu` to Dlog ByPass List), not through `sdb root on`.
- I set the Home/startup keys, the Home operation and the foreground init flag Tizen 10 needed. The Tizen 9 variant is back: Home button, direct standby, cold boot through Samsung’s boot animation and then SofaSlate, with no Samsung Home screen.
- Current build: SofaSlate 1.1.4. One Q8F, one firmware. This is a debug path, not a Samsung feature.
- Links: [CleanFrame](https://github.com/nthnclrk/CleanFrame) · [SofaSlate](https://github.com/SysReese/SofaSlate) · [the rooting guide](https://github.com/SysReese/SofaSlate/blob/main/docs/rooting.md)

## The TV was fine. Then Samsung updated it.

I have a Samsung 75-inch Q8F. It is a good panel with a software layer that insists on showing me Samsung’s idea of a home screen. I replaced that layer with CleanFrame, Nathan Clark’s quiet, photographic launcher: my apps, a Norwegian fjord, the time, the weather, no carousel of things Samsung would like me to watch.

On Tizen 9 it was perfect. CleanFrame was the Home app. The physical Home button opened it. A cold boot brought it back. I had achieved the exotic dream of a television that behaves like a television.

Then the TV updated to Tizen 10.

The app was gone. The Home button went back to Samsung Home. The startup values were reset. Samsung had performed a firmware update and, as a side effect, redecorated my living room.

## What actually broke

The app was never blocked. That is the important part. After the update the signed widget still installed, still appeared in the app list, and still launched. What changed was which application the system treated as Home and what it started at boot.

| | Tizen 9 | Tizen 10 |
| --- | --- | --- |
| Default Home operation | CleanFrame | Samsung Home |
| `home_appid` | CleanFrame | Samsung Home |
| `startup_appid` | CleanFrame | Samsung Home / TV viewer |
| `booting_appid_backup` | CleanFrame | Samsung Home / TV viewer |
| Home button | CleanFrame | Samsung Home |

Three doors had closed:

1. The firmware reset the stored assignment.
2. The old developer-side execution path was gone. `intershell_support` was disabled, and the SDB daemon’s package-name injection was filtered. The SDK-user trick that had worked before no longer ran.
3. An installed app calling `app_operation_set_current_app` from its own context got `-13`, permission denied. The readback stayed on Samsung Home.

That is the short version. The longer version is in [the Tizen 9 to 10 story](https://github.com/SysReese/SofaSlate/blob/main/docs/tizen9-to-tizen10.md), including what the evidence does and does not prove.

## Why I rooted it

I am not trying to pirate anything. I am not trying to bypass a paywall, unlock a region, or turn the TV into a crypto miner. I want my Home button to open my launcher. That is the entire ambition.

I bought the panel. I bought the stand. I pay for the electricity. The first screen is part of the device, and the device is mine. Samsung’s official startup settings offer Smart Hub Home, the last source, and a few variations of “not your app.” There is no supported “boot into this third-party launcher” switch. The update had removed the one I had built.

So I went looking for the layer underneath the settings menu. This is the part where a normal person calls support and a security person opens `sdb capability`.

## Recon: the flags say no; the debug menu says hold my beer

The TV’s developer interface is honest about its posture:

```text
sdbd_rootperm:disabled
rootonoff_support:disabled
intershell_support:disabled
```

If you read those flags and stop, you conclude that root is off and the shell is closed. Both are true for the normal paths. They are also not the whole story.

The TV exposes a root-marked SDB conversion called `hyperuart_vddebugmenu`. It starts the TV’s debug menu with elevated privilege. The menu’s “Dlog ByPass List” handler takes a task name and passes it to `system()` without quoting or validating it. A task beginning with `x;` escapes the intended command and runs as root.

I used the public [geckods/samsung-tizen-root](https://github.com/geckods/samsung-tizen-root) technique and its `tvroot.sh` wrapper. The first test is read-only:

```sh
sdb connect <TV_IP>:26101
./tvroot.sh <TV_IP>:26101 'id; head -c1 /etc/shadow | wc -c'
```

```text
uid=0(root) gid=0(root) ... context="User::Shell"
1
```

The `1` is the byte count from reading the first byte of `/etc/shadow`. Root is real. It is also transient: one command per invocation, no persistent shell, no installed service. The debug menu kills the `dlogd_sdb` log relay on the way in; a reboot brings it back.

I have seen production PHP with better input validation. But I am not here to fix Samsung’s debug menu. I am here to set three vconf keys.

## The way back

On Tizen 9 the setup was almost boring:

```text
db/appfw/home_appid            = YxxkPd0OCG.CleanFrame
db/appfw/startup_appid         = YxxkPd0OCG.CleanFrame
db/appfw/booting_appid_backup  = YxxkPd0OCG.CleanFrame
auto_start                     = 1
Home operation                 = YxxkPd0OCG.CleanFrame
```

The archived Tizen 9 widget had no `tizen:service`, no `tizen:app-control`, no metadata. It was a plain web app. The system did the rest.

Tizen 10 is less romantic. With CleanFrame as the root app, the boot manager starts the web app with `__K_BG_LAUNCH enable`, hidden and suspended. The panel shows a still background, the UI waits, and the first boot after the change can freeze. That is not a Home screen; that is a hostage situation.

The working Tizen 10 version adds three things:

1. **The foreground flag.** `memory/appfw/is_root_app_init_mode_fg = 1`. Without it the boot manager creates the web root app hidden and suspended, which is exactly the still background and dead UI described above. With it, the app is created in the foreground and paints normally.
2. **A one-time self-raise** in the app, for the cases where it still starts hidden. At startup it calls `tizen.application.launch` on its own ID: once per session, and only when the document is hidden.
3. **A boot hook.** `/opt/etc/parseinfo.sh` runs through `AT-HUB.service`; a `gawk` hook writes `/proc/target_version` and waits for the first screen before the system brings the app up.

No wake watcher. That was the fallback for the Samsung-Home-root arrangement. With CleanFrame as the root app the TV resumes it itself, and a second `app_launcher -s` on top of the resume only causes trouble.

The Tizen 9 variant is back. The Home button opens SofaSlate. Standby opens SofaSlate directly, with a brief black transition and no Samsung Home. Cold boot shows Samsung’s boot animation, then SofaSlate; no Samsung Home screen. The web runtime still takes roughly 10-30 seconds. I can live with the boot animation; I could not live with Samsung owning the Home button.

### The 30-second ghost reload

For a while, standby had a party trick: it opened CleanFrame, felt responsive, and then about thirty seconds later went dark for a second and froze the UI. Very dramatic. Very useless.

The watcher log gave it away:

```text
STATE none -> standby
WAKE state=standby gap=14
... successfully launched pid = 495
RAISE AGAIN
... successfully launched pid = 495
STATE standby -> lcdon
```

The watcher was firing while the TV was still in standby, before the panel came on, and launching the app twice. The root app was already being resumed by the TV. The extra `app_launcher -s` was re-triggering the web app: the dark reload, the brief unresponsiveness. The watcher was a fallback for the Samsung-Home-root configuration; with CleanFrame as the root app it was redundant. I stopped it. The standby path is being re-tested with the watcher out of the picture.

This is the part of the project that is a lab notebook, not a product.

## The certificate plot twist

The app had to be rebuilt. The original author certificate was there, but its password was not. Tizen’s certificate manager looked at me the way a bouncer looks at an expired ID.

I created a new standard Samsung developer certificate and profile (`SofaSlateQ8F`), kept the same package and app ID, and tried an in-place update. The TV replied:

```text
install failed[118, -11], reason: Author certificate not match
```

The politest way to say “nice try, new guy.” Tizen enforces author continuity for updates. The fallback was a fresh install with the same package/app ID, followed by restoring the app data from a verified backup. The Home and boot configuration references the app ID, so it survived. The preferences survived too. The certificate drama did not.

## What works now

| Thing | Status |
| --- | --- |
| Physical Home button | Opens SofaSlate |
| Standby wake | Opens SofaSlate directly, brief black transition, no Samsung Home |
| Cold boot | Samsung boot animation, then SofaSlate; no Samsung Home screen; ~10-30 s |
| Apps, live wallpapers, inputs, sound | Working |
| Samsung approval | None. This is a debug path, not a vendor feature. |

The current build is **SofaSlate 1.1.4**, signed with the new certificate. One Q8F, one firmware (`T-RSLFDEUC-0100-2103.1`). No claim for any other model, panel, region or firmware.

## If you are going to do this

- **Back up first.** App data, native values, the signed widget. A bad write can leave the TV without a Home app.
- **Do not uninstall the launcher while it is the Home target.** This Q8F has no uninstall hook that restores the previous home app. Point Home back to Samsung first.
- **Power-cycle with the remote.** On this Q8F, `systemctl reboot` and the systemd Reboot method froze the panel. The power button is the recovery tool.
- **Expect firmware updates to reset it.** Re-check the values after every update.
- **One TV, one firmware.** The debug-menu path is not a universal exploit. It requires Developer Mode, a registered host address and SDB on your own LAN.
- **This is not a Samsung feature.** Samsung did not sign off on it. The debug menu did.

The detailed operational guide, including the exact vconf keys, the boot hook, the watcher fallback and the rollback, is [here](https://github.com/SysReese/SofaSlate/blob/main/docs/rooting.md). The Tizen 9 to 10 post-mortem is [here](https://github.com/SysReese/SofaSlate/blob/main/docs/tizen9-to-tizen10.md).

## What’s next

- **Other TVs.** This is one Q8F on one firmware. The debug-menu path is model- and firmware-specific. I need testers with other Samsung Tizen TVs, especially Tizen 10, who are willing to try it on their own hardware and report the exact model, firmware and result. Own risk, backup first, no warranty.
- **A setup wizard.** The launcher should greet a new owner with a proper first-run setup: pick apps, pick a motif (Norway, Cyberpunk, custom), pick photos and animations, choose layout, clock and weather. Drop your own wallpapers and clips into the motif folder, build, install. Customisation should not require editing JSON by hand.
- **More firmware coverage.** Every update is a new puzzle. The more builds we test, the better the map.

## Dear Samsung

Feel free to update again. We’ll find another way.

We’ve got backups, a debug menu and a stubborn belief that the person who paid for the panel gets to choose the first screen. You can take the Home button out of the settings. You can’t take the ownership out of the hardware.

We bought it. We own it. Suck it, respectfully.

## References

- [CleanFrame](https://github.com/nthnclrk/CleanFrame), Nathan Clark’s original launcher, the foundation of this fork.
- [SofaSlate](https://github.com/SysReese/SofaSlate), this project, the Q8F adaptation.
- [geckods/samsung-tizen-root](https://github.com/geckods/samsung-tizen-root), the public debug-menu root research.
- [SofaSlate rooting guide](https://github.com/SysReese/SofaSlate/blob/main/docs/rooting.md), the exact steps, written for this TV.
- [The Tizen 9 to 10 story](https://github.com/SysReese/SofaSlate/blob/main/docs/tizen9-to-tizen10.md), what the update changed and what the evidence can support.
- [Samsung TV app development](https://developer.samsung.com/smarttv/develop/), the supported app APIs, which are not the same thing as the supported Home assignment.
