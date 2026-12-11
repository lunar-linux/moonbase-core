# Does not automatically pick up $CFLAGS
make CXFLAGS="$CFLAGS" UDEVDIR=/usr/lib/udev BINDIR=/usr/sbin &&

prepare_install &&

# install-systemd: the units mdadm's udev rules ask for, among them
# mdadm-last-resort@.timer, which starts an array degraded when a member is
# missing (dracut puts it in the initramfs), and mdmonitor.service
make BINDIR=/usr/sbin UDEVDIR=/usr/lib/udev SYSTEMD_DIR=/usr/lib/systemd/system \
     install install-systemd &&

# Some non-usr-merged systems considerations
if [[ ! -L /bin ]]; then
  ln -sfv /usr/sbin/mdadm /bin/ &&
  ln -sfv /usr/sbin/mdmon /bin/
fi
