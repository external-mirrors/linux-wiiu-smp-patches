# smp-patches

Patches to enable SMP on the Espresso processor found in the Wii U.

## Context

The Wii U uses a tri-core PowerPC 750, but there was an errata affecting the load-exclusive and store-exclusive instructions used to implement atomics. To work around it, a cache flush needs to be inserted before each stwcx instruction - on Linux, this means patching compilers, libraries, the kernel, etc.

## Using (Gentoo)

I'm pretty new to Gentoo crossdev, so not 100% sure on this, but here's what I tried.

Copy the patches into the appropriate folders:
```
/etc/portage/patches/cross-powerpc-espresso-linux-gnu/gcc/gcc-13.2.0-espresso-cpu.patch
/etc/portage/patches/cross-powerpc-espresso-linux-gnu/glibc/glibc-2.38-espresso.patch
```

Then bootstrap your crossdev:
```shell
crossdev --genv 'EXTRA_ECONF="--with-cpu=espresso"' --target powerpc-espresso-linux-gnu
```

I'm not sure `--with-cpu` is the most Gentoo-y way to do this, need to check with the crossdev folks.

Copy the patches again:
```
/usr/powerpc-espresso-linux-gnu/etc/portage/sys-devel/gcc/gcc-13.2.0-espresso-cpu.patch
/usr/powerpc-espresso-linux-gnu/etc/portage/sys-libs/glibc/glibc-2.38-espresso.patch
```

Crossdev now works as usual. If you want a gcc that *runs on* PowerPC, do:
```
EXTRA_ECONF="--with-cpu=espresso" powerpc-espresso-linux-gnu-emerge --ask gcc
```

## Using (crosstool-ng)

Copy patches:
```
crosstool-ng-1.26.0/packages/gcc/13.2.0/gcc-13.2.0-espresso-cpu.patch
crosstool-ng-1.26.0/packages/glibc/2.38/glibc-2.38-espresso.patch
```

YMMV with other versions.

linux-wiiu appropriate config:
```
CT_CONFIG_VERSION="4"
CT_ARCH_POWERPC=y
CT_ARCH_CPU="espresso"
CT_TARGET_VENDOR="espresso"
CT_KERNEL_LINUX=y
CT_GLIBC_KERNEL_VERSION_CHOSEN=y
CT_GLIBC_MIN_KERNEL_VERSION="4.19.0"
```
