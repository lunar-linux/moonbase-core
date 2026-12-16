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

# ISO and cloud-image installs built before lunar-iso registered stage1's
# dependency caches have these pam.d files untracked (unpacked from
# aaa_base), so upgrades never replaced them. A tracked, unedited copy is
# already gone at this point (lrm --upgrade), so one that is still here and
# matches a version moonbase shipped is untracked: install ours over it while
# installwatch runs, which also makes it tracked. Edited files never match
# and are kept.
PAMD_RC=0 &&
while read -r PAMD_FILE PAMD_SUM; do
  if [ "$(sha256sum 2>/dev/null < /etc/pam.d/$PAMD_FILE | cut -d' ' -f1)" = "$PAMD_SUM" ]; then
    message "${MESSAGE_COLOR}Replacing untracked stock /etc/pam.d/$PAMD_FILE${DEFAULT_COLOR}"
    install -m644 $SCRIPT_DIRECTORY/pam.d/$PAMD_FILE /etc/pam.d/$PAMD_FILE || PAMD_RC=1
  fi
done << EOF &&
system-auth 7f6ccae0b0ec341b1331806d8cb86be48ae55a8045ef81614631d69b6135f67c
system-auth ce264951de6d08525fd78690ac8ee158e8233d3e96de083d8ce8b6ae980c388c
system-auth b3a57c593f2669361bb02b124bdd0d30ae708b76f89b6c930a70313a0ee59e2f
system-auth d626cd19c16241b45d116e46c46b586b1842de901a93f9fb823163b34a99c54c
system-auth b5577a026e9d9fb654d894f738d21f4f73c74691914a3538bf19f69385f76711
system-auth 7d40131ac4b09f48aeee7d3cadaf82ce34ebe2bb9cad9dfe35f54449371e9724
other 85fe73d7989ea2d041fccdbfffad7e63711d10e6ce1394f583bda432c4115ff8
EOF
[ $PAMD_RC -eq 0 ] &&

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
