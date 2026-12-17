# Mali Utgard kernel driver

This is the Arm Mali Utgard (Mali-400 and Mali-450) kernel driver,
release `r5p0-01rel0` with the Rockchip changes, taken from the
[Rockchip Linux kernel](https://github.com/rockchip-linux/kernel)
(`drivers/gpu/arm/mali400`, branch `develop-6.12`) and modified to build
as an external module against mainline kernels.

It exposes the `/dev/mali` device with the Utgard user/kernel interface
version 900, for the proprietary Rockchip Mali userspace libraries for
the Mali-400 (RK3036, RK312x, PX3SE) and Mali-450 (RK3328, RK3528),
release r7p0.

## Changes compared to the Rockchip kernel

- The Rockchip vendor kernel hooks (OPP selection, system monitor, IPA
  power model) are only used when `CONFIG_ROCKCHIP_OPP` is enabled.
- The default configuration of out-of-tree builds is set by `Kbuild`:
  Mali-400 and Mali-450 support, resources from the device tree, devfreq
  when the kernel has it.
- The mainline device trees are supported: `arm,mali-400` compatible,
  Mali-450 detected from any compatible, lower case interrupt names,
  `core` clock, OPP table of the GPU node.
- The reset lines of the GPU node (`resets`) are deasserted, as needed
  by the Allwinner SoCs.
- Compatibility with Linux 7.3.

The kernel tree layout is kept, to make it easy to compare with and to
update from the Rockchip kernel. Only the `mali` directory is built, not
UMP.

## Status

Build-tested with Linux 7.3 on arm and arm64. **Not tested on hardware
yet.**

## Kernel configuration

The mainline DRM driver for the same GPUs (`CONFIG_DRM_LIMA`) must be
disabled or not loaded, as it binds to the same device tree node.

`CONFIG_PM_DEVFREQ` and `CONFIG_DEVFREQ_GOV_SIMPLE_ONDEMAND` are needed:
the GPU clocks and supply are only enabled by the devfreq code.

## Device tree

The mainline device tree binding is used: [arm,mali-utgard.yaml](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/devicetree/bindings/gpu/arm,mali-utgard.yaml).

## Build and installation

```
make KDIR=<linux build directory> ARCH=<arm|arm64> CROSS_COMPILE=<prefix>
make KDIR=<linux build directory> INSTALL_MOD_PATH=<target directory> modules_install
```

The module is `mali.ko`.

## License

GPL-2.0, see `LICENSE`.
