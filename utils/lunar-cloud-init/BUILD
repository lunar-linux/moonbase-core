# The release tarball carries a prebuilt static binary and, in src/, the
# vendored source it was built from. When the optional go dependency is
# enabled, build it from that source instead (offline, same flags as the
# release).
if in_depends $MODULE go; then
  (
    cd src &&
    CGO_ENABLED=0 GOTOOLCHAIN=local GOFLAGS=-mod=vendor GOCACHE=$SOURCE_DIRECTORY/.gocache \
      go build -trimpath -buildvcs=false -ldflags "-s -w -X main.version=$VERSION" \
      -o ../usr/bin/cloud-init ./cmd/cloud-init
  ) || return 1
fi &&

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
install -D -m644 -t /usr/share/doc/$MODULE usr/share/doc/lunar-cloud-init/* &&

# Enable per the shipped preset; inert without a seed. Done here rather than
# in POST_INSTALL so installwatch logs the links. disable first: systemctl
# doesn't touch a link that already exists, so it would go unlogged.
UNITS="cloud-init.target cloud-init-local.service cloud-init.service cloud-final.service" &&
systemctl -q disable $UNITS &&
systemctl preset $UNITS
