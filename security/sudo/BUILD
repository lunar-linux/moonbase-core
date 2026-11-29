# nano may not be installed yet when building in a fresh ISO chroot
EDITOR=$(which $EDITOR 2>/dev/null || which nano 2>/dev/null || echo /usr/bin/nano) &&

OPTS+=" --enable-tmpfiles.d \
        --with-editor=$EDITOR \
        --with-rundir=/run/sudo \
        --with-vardir=/var/db/sudo \
        --with-sendmail=/usr/bin/sendmail"

OPTS+=" --sbindir=/usr/bin"

default_build &&

# installed outside systemd.d so lin doesn't offer to enable it by default
install -D -m644 $SCRIPT_DIRECTORY/files/sudo_logsrvd.service \
                 /usr/lib/systemd/system/sudo_logsrvd.service
