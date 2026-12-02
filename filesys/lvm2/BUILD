# pkg-config prints nothing before systemd is installed (ISO stage1)
UNITDIR=$(pkg-config systemd --variable=systemdsystemunitdir 2>/dev/null)

OPTS+=" --with-udev_prefix=/usr \
        --with-systemdsystemunitdir=${UNITDIR:-/usr/lib/systemd/system}"

OPTS+=" --libdir=/usr/lib  \
        --enable-fsadm     \
        --enable-cmdlib    \
        --enable-dmeventd  \
        --enable-pkgconfig \
        --enable-udev_sync \
        --enable-udev_rules"

default_build &&

make install_system_dirs
