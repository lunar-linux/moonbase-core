# Do not install firmware on modules_install
sedit '/Makefile.*__fw_modinst/d' Makefile

# The kernel's name for the architecture and its boot image
case "$(arch)" in
  i?86)    MYARCH=i386  KIMAGE=bzImage ;;
  aarch64) MYARCH=arm64 KIMAGE=Image   ;;
  *)       MYARCH=$(arch) KIMAGE=bzImage ;;
esac

PATCH_VERSION=$(echo $VERSION | cut -d . -f 3)
FULL_VERSION=$(echo $VERSION | cut -d . -f 1,2).${PATCH_VERSION:-0}

echo | make oldconfig
LD_PRELOAD= cp .config $CONFIG_CACHE/.config.current
rm -f arch/${MYARCH}/boot/$KIMAGE

make ${MAKES:+-j$MAKES} $KIMAGE &&
make ${MAKES:+-j$MAKES} modules &&
backup_mods_krnl $FULL_VERSION &&
prepare_install &&
make INSTALL_MOD_STRIP=1 modules_install &&

cp arch/${MYARCH}/boot/$KIMAGE /boot/vmlinuz-$FULL_VERSION-$(arch) &&
cp System.map /boot/System.map-$FULL_VERSION-$(arch) &&
gzip -c -9 .config > /boot/config-$FULL_VERSION-$(arch).gz
