./configure --prefix=/usr \
            --sysconfdir=/etc \
            --localstatedir=/var \
            --sbindir=/usr/bin \
            --without-default-features \
            --without-default-devices \
            --disable-system \
            --disable-user \
            --disable-tools \
            --disable-docs \
            --disable-download \
            --enable-guest-agent &&

ninja ${MAKES:+-j${MAKES}} -C build qemu-ga &&

prepare_install &&

install -D -m755 build/qga/qemu-ga /usr/bin/qemu-ga &&
install -D -m644 $SCRIPT_DIRECTORY/files/qemu-guest-agent.service \
                 /usr/lib/systemd/system/qemu-guest-agent.service &&
install -D -m644 $SCRIPT_DIRECTORY/files/99-qemu-guest-agent.rules \
                 /usr/lib/udev/rules.d/99-qemu-guest-agent.rules
