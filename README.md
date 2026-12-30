# brcmsmac, with a fix for lost frames

Linux's Wi-Fi driver `brcmsmac` for Broadcom's BCM4313, BCM43224 and BCM43225, from Linux 7.3.4, with three bugs fixed. It installs with
DKMS in place of the kernel's own `brcmsmac`.

Without the fix, the driver never tells the kernel's rate control that a frame was lost. When the connection gets worse, it stays at
the fastest speed and goes on losing frames, instead of slowing down to a speed that gets through.

It was made for an Asus Eee PC 1015PEM that runs [LunaticOS](https://github.com/chrisnew/LunaticOS). It is not an official version of the
driver, and the fixes are not in Linux.

## Does it help me?

Look up your card and its driver:

```sh
lspci -nnk | grep -iA3 network
```

| You see | Then |
|---|---|
| `Kernel driver in use: brcmsmac` | this is your driver |
| `b43`, `wl`, `brcmfmac` or anything else | this is not for you |

| Problem | Does this driver help? |
|---|---|
| Connected, but slow or with many lost packets when the signal is weak or disturbed | It should: this is the bug that is fixed |
| Good signal, but not very fast | No, the speed there is the same |
| Cannot join a network where many others are on the air (a fair, a conference) | No. The BCM4313 only has 2.4 GHz, and there it seems to wait too long for a free channel (likely, not proven). Use a cable or a 5 GHz USB stick |

## What you need

- **A kernel 7.3.x** (`uname -r`). On any other kernel DKMS refuses to build it, and the kernel's own driver stays in use.
- DKMS, a compiler and your kernel's headers. On Debian and Ubuntu:

  ```sh
  sudo apt install dkms git build-essential linux-headers-$(uname -r)
  ```

- The card's firmware, which the kernel's own driver needs too (`firmware-brcm80211` on Debian).

## Install

```sh
git clone https://github.com/winhistory/brcmsmac.git
cd brcmsmac
sudo dkms install .
```

Building takes a few minutes on an old netbook. Then restart the computer, or load the new driver at once (this cuts the Wi-Fi for a few
seconds, so don't do it over ssh through that Wi-Fi):

```sh
sudo modprobe -r brcmsmac && sudo modprobe brcmsmac
```

DKMS builds it again by itself for each new 7.3 kernel.

**Secure Boot:** if it is on, the kernel only loads modules signed with a key it knows. DKMS signs with its own key, which you have to
enrol once (`sudo mokutil --import /var/lib/dkms/mok.pub`, then restart and confirm).

## Check that it is in use

```sh
modinfo -n brcmsmac              # should end in updates/dkms/brcmsmac.ko (or .ko.xz, .ko.zst)
cat /sys/module/brcmsmac/taint   # should contain an O; empty means the kernel's own driver is loaded
```

`iw dev` names your Wi-Fi interface, and `iw dev NAME link` shows the current speed: with this driver, `tx bitrate` goes down when
the connection gets worse.

## Update

`dkms status brcmsmac` shows the version you have. To go from 7.3.4.1 to the newest one, in the folder you cloned:

```sh
git pull
sudo dkms remove brcmsmac/7.3.4.1 --all
sudo rm -r /usr/src/brcmsmac-7.3.4.1
sudo dkms install .
```

Then restart, or load it at once as above.

| Version | What is new |
|---|---|
| 7.3.4.2 | each frame gets its own retries (fix 3), by [@crazycusti](https://github.com/crazycusti) |
| 7.3.4.1 | the first version, with fixes 1 and 2 |

## Remove

```sh
sudo dkms remove brcmsmac/7.3.4.2 --all
sudo rm -r /usr/src/brcmsmac-7.3.4.2
```

After a restart the kernel's own driver is back.

## What is fixed

1. **Lost frames count** (`brcmsmac/ampdu.c`). The driver sends frames in groups (A-MPDU). When one of them ran out of tries, the driver erased
   the number of tries before it reported the frame, and left out the flag `IEEE80211_TX_STAT_AMPDU`. The rate control (minstrel_ht) skips such a
   report. Now the tries are kept and the flag is set.
2. **Default priorities go to the right queues** (`brcmsmac/main.c`). The defaults for voice, video, best effort and background were
   handed over in the wrong order. The kernel normally sets them again right after, and no difference was measured.
3. **Each frame gets its own retries** (`brcmsmac/ampdu.c`). The driver reuses the same retry counter every 64 sequence numbers
   within a traffic identifier (TID). It now clears the counter when it gives up on a frame, so the next frame using that slot
   can still be retried.

Nothing else in the driver is changed. The first commit is Linux's source as it is, so `git log -p -- brcmsmac` shows every change.

### Measured

**Lost frames count (fix 1).** On an Eee PC 1015PEM (BCM4313, PCI ID `14e4:4727`), Debian 13 with kernel 7.3.4, sending UDP as fast as it goes. From second 2 on, a test build
of each driver treated every frame faster than MCS 2 as not received. Each driver ran twice, taking turns.

| | Speed it chose | Frames lost |
|---|---|---|
| Linux's driver | stayed at 72.2 Mbit/s | about half, in every second |
| This driver | about 20 Mbit/s after 1 to 2 seconds | about half in the first second, 6 to 10 % in the next, then none |

With a good connection both sent 36 to 41 Mbit/s.

**Each frame gets its own retries (fix 3).** On the same computer, connected to a phone's hotspot. Test builds with fixes 1 and 2, without and with fix 3,
first treated every try as not received for 0.4 seconds, which uses up the retries of many frames. Then, for 1.3 seconds, only the first try of each
frame was treated so. A driver that tries again loses nothing then.

| | Lost in round 1 | Lost in round 2 |
|---|---|---|
| Without fix 3 | 363 of 709 frames | 486 of 959 |
| With fix 3 | 1 of 836 | 0 of 1002 |

### Not tested

- The losses above were simulated in the driver. A really weak signal was not tried.
- Only that one computer, with a BCM4313. The BCM43224 and BCM43225 use the same code for this, but nobody has tried them yet. If you
  do, please [open an issue](https://github.com/winhistory/brcmsmac/issues) and say how it went.

## Other kernels

The driver uses the kernel's internal Wi-Fi interface, which changes between kernel series, so this source is only for 7.3. For another
series, put the three fixes into that kernel's own source:

```sh
cd linux
patch -p1 < .../patches/0001-*.patch
patch -p1 < .../patches/0002-*.patch
patch -p1 < .../patches/0003-*.patch
```

If they apply and it builds, a pull request with that series is welcome.

## Source and licence

`brcmsmac/` and `include/` are `drivers/net/wireless/broadcom/brcm80211/brcmsmac` and `.../include` from
[Linux 7.3.4](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/wireless/broadcom/brcm80211?h=v7.3.4), written by
Broadcom and the Linux wireless developers. The licence is ISC, except for `brcmsmac/led.c` (GPL-2.0); see [LICENSE](LICENSE).
The firmware is not part of this repository.
