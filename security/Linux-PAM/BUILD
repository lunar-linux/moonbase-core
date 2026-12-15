# Linux-PAM >= 1.7.0 builds with meson only. Keep the classic layout:
# libraries in /lib, modules in /lib/security, helpers in /sbin, and
# no vendordir so configs stay in /etc/security.
OPTS+=" --libdir=/lib
        --sbindir=/sbin
        -Dsecuredir=/lib/security
        -Dvendordir=
        -Ddocdir=/usr/share/doc/Linux-PAM
        -Ddocs=disabled
        -Dexamples=false
        -Daudit=disabled
        -Dselinux=disabled
        -Dnis=disabled
        -Deconf=disabled
        -Delogind=disabled
        -Dpwaccess=disabled
        -Dopenssl=enabled
        -Dpam_lastlog=enabled
        -Dpam_userdb=disabled" &&

default_meson_config &&
ninja -C $MODULE-$VERSION/ ${MAKES:+-j$MAKES} &&

# Test our modules, we don't want a broken system
find $SOURCE_DIRECTORY/$MODULE-$VERSION/modules -name "pam*.so" | while read module; do
  if ! env LD_LIBRARY_PATH=$SOURCE_DIRECTORY/$MODULE-$VERSION/libpam \
       sh $SOURCE_DIRECTORY/$MODULE-patches-$PVERSION/dlopen.sh $SOURCE_DIRECTORY -ldl -lpam -L$SOURCE_DIRECTORY/$MODULE-$VERSION/libpam ${module} ; then
    echo ERROR module: ${module} cannot be loaded.
    exit 1
  fi
done &&

prepare_install &&
ninja -C $MODULE-$VERSION/ install &&

for i in auth acct passwd session; do
  ln -sf pam_unix.so /lib/security/pam_unix_${i}.so
done &&

for i in ${MODULE}-patches-${PVERSION}/limits.d/*.conf; do
  [ -f /etc/security/limits.d/${i##*/} ] || install -m 644 $i /etc/security/limits.d/
done &&

# meson does not setuid unix_chkpwd and pam_timestamp_check
chmod 4711 /sbin/unix_chkpwd &&
chmod 4711 /sbin/pam_timestamp_check &&

gather_docs AUTHORS Copyright NEWS &&

( [ -f /etc/environment ] || touch /etc/environment )
