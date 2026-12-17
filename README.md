# ADS-B Exchange Environment for NixOS PIs

## Introduction

This simple repo provides instructions for building a minimal Debian filesystem to be run under `systemd-nspawn`.

The image is built from **Debian trixie** (13). The feed client install inside the guest (feedclient/mlat-client/readsb) requires `pkg-config` for the readsb build — see the setup notes in the consuming repo; the upstream installer does not install it itself.

When the VM is up and running, [ADS-B Exchange feed client](https://github.com/ADSBexchange/feedclient) can be installed interactively by following its instructions:

```sh
sudo machinectl shell adsbexchange
# ensure pkg-config is installed before the readsb build (upstream does not install it):
apt install -y pkg-config
curl -L -o /tmp/axfeed.sh https://adsbexchange.com/feed.sh
bash /tmp/axfeed.sh
```

## Creating the Filesystem

### Automated Build (canonical)

The `rootfs.tar.gz` filesystem image is built automatically by GitHub Actions and published as a release artifact. This process is triggered whenever a new Git tag (e.g. `v1.0.0`) is pushed to the repository.

The CI workflow builds the image for `arm64` (the target architecture for the Raspberry Pi) on `ubuntu-latest` and uploads `rootfs.tar.gz` to the matching release tag.

You can download the latest `rootfs.tar.gz` from the **Releases** page for this repository.

### Local Build (NixOS)

If you are running NixOS, you can build the rootfs locally using the provided flake.

1.  **Enable ARM Emulation** (if building for arm64 on x86_64):
    Add the following to your `configuration.nix`:
    ```nix
    boot.binfmt.emulatedSystems = [ "aarch64-linux" ];
    ```
    Note that this is **not reliable on WSL**: the qemu binfmt handler does not exist inside the debootstrap chroot, so the arm64 `chroot ... true` invocation fails (`No such file or directory`, exit 127). On WSL, build the image via CI (or build for `amd64` natively). On a native arm64 host, `sudo build-rootfs arm64` works directly.

2.  **Run the Build Script**:
    ```sh
    nix develop
    # Build for current system (default)
    sudo build-rootfs
    # Or specify an architecture
    sudo build-rootfs arm64
    ```

The resulting tarball will be named `rootfs-arm64.tar.gz` or `rootfs-amd64.tar.gz`.

## Running the Environment

Creation of the systemd unit files is out-of-scope but assuming that is all setup proceed as follows:

```sh
sudo mkdir -p /var/lib/machines/adsbexchange
sudo tar -xpzf rootfs.tar.gz -C /var/lib/machines/adsbexchange --numeric-owner --xattrs --xattrs-include='*'
sudo systemctl start systemd-nspawn@adsbexchange.service
machinectl list
sudo machinectl shell adsbexchange
```

Note that the image is an empty base system — it does not contain the feed client. After the guest boots, install feedclient as described in the Introduction; the stats poster is a separate installer (see the setup notes in the consuming repo).

## Updating

The feed + MLAT software inside the guest is installed/updated with the official upstream procedure (`feed-update.sh`), not by rebuilding this image. The full procedure and its trixie caveat are documented in the consuming repo's setup notes.
