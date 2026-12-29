make &&
prepare_install &&

install -d -m755 /{etc/{ca-certificates/update.d,ssl/certs},usr/share/ca-certificates} &&
install -D -m644 sbin/update-ca-certificates.8 /usr/share/man/man8/update-ca-certificates.8 &&

make install &&

# Write through tee: a redirect is done by lin's own shell, which installwatch
# doesn't see, so the file would be missing from the install log.
(
  cd /usr/share/ca-certificates &&
  find . -name '*.crt' | sort | cut -b3-
) | tee /etc/ca-certificates.conf > /dev/null &&

# Make CA bundle present in the most popular places.
mkdir -p /etc/pki/tls /usr/share/ssl &&
ln -sf /etc/ssl/certs /etc/pki/tls/certs &&
ln -sf /etc/ssl/certs /usr/share/ssl/certs &&
ln -sf /etc/ssl/certs/ca-{certificates,bundle}.crt &&
/usr/sbin/update-ca-certificates --fresh &> /dev/null
