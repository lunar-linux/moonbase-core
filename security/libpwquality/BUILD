# Install pam_pwquality.so where Linux-PAM looks for modules. The default,
# $libdir/security, is /usr/lib/security, which PAM only searches on
# usr-merged systems. No static libraries: nothing links libpwquality
# statically, and a static PAM module is useless. No libtool archives
# either: PAM never reads one, and libpwquality needs none to link.
# No Python bindings: this is a core module and must not pull in python.
OPTS+=" --with-securedir=/lib/security
       --disable-python-bindings
       --disable-static" &&

default_build &&

rm -f /lib/security/pam_pwquality.la /usr/lib/libpwquality.la
