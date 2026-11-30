prepare_install &&

install -D -m755 usr/bin/cloud-init /usr/bin/cloud-init &&

for UNIT in usr/lib/systemd/system/* usr/lib/systemd/system-preset/*; do
  install -D -m644 $UNIT /$UNIT || return 1
done &&

install -D -m644 etc/cloud/templates/hosts.lunar.tmpl /etc/cloud/templates/hosts.lunar.tmpl &&
install -D -m644 etc/cloud/cloud.cfg.d/README /etc/cloud/cloud.cfg.d/README &&

# local changes belong in /etc/cloud/cloud.cfg.d; never overwrite cloud.cfg
if [ ! -e /etc/cloud/cloud.cfg ]; then
  install -D -m644 etc/cloud/cloud.cfg /etc/cloud/cloud.cfg
fi &&

install -d -m755 /var/lib/cloud &&
install -D -m644 -t /usr/share/doc/$MODULE usr/share/doc/lunar-cloud-init/*
