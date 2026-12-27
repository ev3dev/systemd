# systemd for ev3dev

This is a fork of Debian's `systemd` package for ev3dev-trixie. It has the same
version of systemd, but programs and services start faster on the LEGO
MINDSTORMS EV3.

Please report problems with this package to [ev3dev][issues], not to Debian or
systemd.

## Changes

* Patches in [`debian/patches`](../debian/patches) for the slow CPU of the EV3.
* `systemd-executor`, `udevd` and `systemctl` load fewer libraries.
* Features that the EV3 does not need are turned off, for example SELinux,
  seccomp, AppArmor, TPM and disk encryption. Most of them are turned off by
  Debian's `stage1` build profile.

## Installing

Do not replace Debian's package with this one on a running system. Services
cannot start until the update is complete, and the EV3 does not boot if it loses
power before that. Install it when the image is made. Updates from one version
of this package to the next do not have this problem.

## Branches

| Branch | Contents |
|---|---|
| `ev3dev-trixie` | our package |
| `debian/trixie` | Debian's package, imported with `gbp import-dsc` |
| `upstream` | the source code of systemd from Debian's tarball |
| `pristine-tar` | data to make the same tarball again |

[issues]: https://github.com/ev3dev/ev3dev/issues
