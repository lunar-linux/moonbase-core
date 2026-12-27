unset CPP CXX CC CFLAGS CXXFLAGS CPPFLAGS LDFLAGS MAKEFLAGS &&

# _EFI_ARCH is the configure target, _EFI_DIR grub's name for it. There is
# no BIOS on aarch64, so no grub for it either
_BIOS=yes
case "$(arch)" in
  x86_64)
    _EFI_ARCH="x86_64"
    _EFI_DIR="x86_64-efi"
    _EFI_EMU="--enable-efiemu"
    ;;
  aarch64)
    _EFI_ARCH="aarch64"
    _EFI_DIR="arm64-efi"
    _BIOS=no
    ;;
  *)
    _EFI_ARCH="i386"
    _EFI_DIR="i386-efi"
    _EFI_EMU="--disable-efiemu"
    ;;
esac

OPTS+=" --prefix=/usr \
        --bindir=/usr/bin \
        --sbindir=/usr/bin \
        --mandir=/usr/share/man \
        --infodir=/usr/share/info \
        --datarootdir=/usr/share \
        --sysconfdir=/etc \
        --enable-nls \
        --enable-mm-debug \
        --enable-boot-time \
        --enable-cache-stats \
        --with-bootdir=/boot \
        --with-grubdir=grub \
        --disable-silent-rules \
        --disable-werror"

if [ "$_BIOS" == "yes" ]; then
  GRUB_BIOS=$SOURCE_DIRECTORY/grub-bios &&
  mkdir -p $GRUB_BIOS &&
  cd $GRUB_BIOS  &&
  ../configure --with-platform="pc" \
               --target="i386" \
               ${_EFI_EMU} \
               $OPTS &&
  # KLUDGE - not sure who's actually supposed to make this file
  mkdir -p grub-core && touch grub-core/extra_deps.lst &&
  make
fi &&

GRUB_EFI=$SOURCE_DIRECTORY/grub-efi &&
mkdir -p $GRUB_EFI &&
cd $GRUB_EFI &&
../configure --with-platform="efi" \
             --target="${_EFI_ARCH}" \
             --disable-efiemu \
             $OPTS &&
# KLUDGE - once again, for the EFI version
mkdir -p grub-core && touch grub-core/extra_deps.lst &&
make &&

prepare_install &&
if [ "$_BIOS" == "yes" ]; then
  cd $GRUB_BIOS &&
  make bashcompletiondir=/usr/share/bash-completion/completions install
fi &&
cd $GRUB_EFI &&
make bashcompletiondir=/usr/share/bash-completion/completions install &&

if [[ ! -d "/etc/default" ]]; then
  mkdir -p /etc/default
fi &&

if [[ ! -f "/etc/default/grub" ]]; then
  install -vm 644 $SCRIPT_DIRECTORY/grub /etc/default/
fi &&

# Clean up some debug files etc
(rm -f /usr/lib/grub/{i386-pc,${_EFI_DIR}}/{*.module,*.image,kernel.exec,gdb_grub,gmodule.pl} || true)
