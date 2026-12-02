export PYTHONDONTWRITEBYTECODE=1 &&

#Unknown group 'rfkill', lets make one
add_priv_group rfkill &&

# chfn and chsh need PAM, which isn't built yet while bootstrapping
if module_installed Linux-PAM; then
  OPTS+=" --enable-chfn-chsh"
else
  OPTS+=" --disable-chfn-chsh"
fi &&

OPTS+=" --enable-agetty     \
        --enable-fsck       \
        --enable-mesg       \
        --enable-partx      \
        --enable-rename     \
        --enable-schedutils \
        --enable-vipw       \
        --enable-newgrp     \
        --enable-write      \
        --disable-kill      \
        --disable-static    \
        --enable-fs-paths-extra=/usr/bin:/usr/sbin"

default_config &&
make ${MAKES:+-j${MAKES}} &&
mkdir _pkg &&
make install DESTDIR=$(cd _pkg && pwd) &&
mv _pkg/sbin/sulogin _pkg/usr/sbin &&
mv _pkg/bin/lsblk _pkg/usr/bin &&
# temporary hack for transition between systemd 258 and >=260
# (split /usr only; on merged /usr the staging merge below covers it)
if [ ! -L /lib ]; then
  cp -l _pkg/bin/mount _pkg/usr/bin &&
  cp -l _pkg/sbin/agetty _pkg/usr/sbin &&
  cp -l _pkg/sbin/swapon _pkg/usr/sbin
fi &&
# end temporary hack
# TODO: implement full /bin -> /usr/bin and /sbin -> /usr/sbin merge
# TODO: then also implement /usr/sbin -> /usr/bin merge
chmod 700 _pkg/usr/bin/wall &&
chmod 4711 _pkg/usr/bin/newgrp &&
if [ -f _pkg/usr/bin/chsh ]; then
  chmod 4711 _pkg/usr/bin/{chsh,chfn}
fi &&
if module_installed systemd; then
  sedit '/ListenStream/ aRuntimeDirectory=uuidd' _pkg/usr/lib/systemd/system/uuidd.socket
fi &&

# On merged /usr, move the staging /bin, /sbin and /lib into /usr so
# cpio doesn't replace the /bin, /sbin and /lib symlinks with directories
if [ -L /lib ] && [ "$(readlink /lib)" = "usr/lib" ]; then
  for _dir in bin sbin lib; do
    if [ -d _pkg/$_dir ] && [ ! -L _pkg/$_dir ]; then
      cp -a _pkg/$_dir/. _pkg/usr/$_dir/ &&
      rm -rf _pkg/$_dir
    fi
  done
fi &&

cd _pkg &&
prepare_install &&
find . -depth -print0 | cpio -0pdmuv / &&

install -g0 -o0 -m755 $SCRIPT_DIRECTORY/make-issue /usr/bin/make-issue &&
install -Dm644 $SCRIPT_DIRECTORY/60-rfkill.rules /usr/lib/udev/rules.d/60-rfkill.rules &&
ln -sf /usr/bin/last /usr/bin/lastb &&

#/usr/lib/tmpfiles.d/uuidd-tmpfiles.conf:6: Failed to resolve user 'uuidd': No such process
add_priv_group uuidd &&
add_priv_user uuidd -d /var/lib/uuidd -g sddm
