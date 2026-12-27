OPTS+=" --sysconfdir=/etc/ssh" &&
default_build &&

# Lunar's defaults, read by the Include at the top of sshd_config. /etc/ssh is
# on lunar's protected list, so like sshd_config an existing copy is kept.
cp $SCRIPT_DIRECTORY/sshd_config.d/10-lunar-defaults.conf . &&
if ! in_depends $MODULE Linux-PAM; then
  # sshd warns about UsePAM when it is built without PAM
  sedit '/^# PAM account/,/^UsePAM/d' 10-lunar-defaults.conf
fi &&
if [ ! -e /etc/ssh/sshd_config.d/10-lunar-defaults.conf ]; then
  install -Dm644 {.,/etc/ssh/sshd_config.d}/10-lunar-defaults.conf
fi &&

# install ssh-copy-id script and man page
install -Dm755 {contrib,/usr/bin}/ssh-copy-id &&
install -Dm644 {contrib,/usr/share/man/man1}/ssh-copy-id.1
