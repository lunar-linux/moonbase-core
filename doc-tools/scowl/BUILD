# The list ships with DOS line endings; strip them
tr -d '\r' < en_US-large.txt > words &&

prepare_install &&
install -D -m644 words /usr/share/dict/words &&
ln -sf words /usr/share/dict/word.list &&
ln -sf words /usr/share/dict/word.lst
