add_priv_user sshd:sshd &&

OPTS=$OPTS" --sysconfdir=/etc/ssh" &&
default_build  &&

# create /var/empty
mkdir -p /var/empty &&
chown root:sys /var/empty &&
chmod 755 /var/empty &&

# drop-in directory read by the Include at the top of sshd_config
install -d -m755 /etc/ssh/sshd_config.d &&

# install ssh-copy-id script and man page
install -Dm755 {contrib,/usr/bin}/ssh-copy-id &&
install -Dm644 {contrib,/usr/share/man/man1}/ssh-copy-id.1
