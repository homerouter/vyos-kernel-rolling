# VyOS rolling Fullcone kernel

Builds the pinned VyOS rolling kernel (see baseline below) with the SONiC Fullcone NAT patch set used by
[`homerouter/aports`](https://github.com/homerouter/aports/tree/main/main/linux-lts):

- `984-add-sonic-fullcone-support.patch` adds the kernel 3-tuple hash table and NAT core logic.
- `986-add-sonic-fullcone-to-nft.patch` adds the nftables `fullcone` expression into `nft_masq.ko`.
- `987-sonic-fullcone-fix-races-and-drops.patch` fixes multi-core concurrency locks and packet drops.

The repository keeps the original shell build flow, updated from current VyOS:

- `build-kernel.sh` builds the rolling kernel with the Fullcone patches.
- `build-intel-qat.sh` builds and signs the matching Intel QAT driver modules.
- `build-linux-firmware.sh` packages firmware selected from the built drivers.

A QEMU boot test exercises the Fullcone path before all generated `.deb`
packages are released.

Run **Build VyOS rolling Fullcone kernel** from the Actions tab. No repository
secrets are required.

## Pinned baseline

The build does not follow upstream `rolling`. As of 2026-12-18 it is pinned
to vyos-build `bf73ac884cee60ae5ac6aade30a2c1cf329037b2`, kernel `6.18.68-1-vyos`, linux-firmware
`20260916`, and container `vyos/vyos-build:rolling@sha256:c8731d9032d1bc686cc3d290c957ccd81a832c804b243240fe14e8f8cd1fe9bf`.
`patches/kernel/0006-perf-jitdump-include-linux-string.h-for-strlcpy.patch`
(copied from vyos-build) fixes the linux-perf build on bookworm glibc 2.36
for kernel >= 6.18.65.

To bump: update `VYOS_BUILD_SHA`, `KERNEL_VERSION`, `KERNEL_REVISION`,
`LINUX_FIRMWARE_COMMIT`
and the container digest in `.github/workflows/build-kernel.yml` together,
sync any new upstream kernel patches/config, pin
`homerouter/vyos-build-action` to the same baseline, then run this workflow
and the ISO workflow. Rollback is reverting that bump commit; previously
published kernel releases stay available for the ISO workflow to pick up.
