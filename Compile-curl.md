- install libssl-dev (remember to copy libssl.a and libcrypto.a!)

- obtain codes from github.com/curl/curl.git
- checkout version (curl-7_59_0)
- ./buildconf
- modify lib/curl_setup.h to disable unused protocols:
  - CURL_DISABLE_FTP disables FTP
  - CURL_DISABLE_LDAP disables LDAP
  - CURL_DISABLE_TELNET disables TELNET
  - CURL_DISABLE_DICT disables DICT
  - CURL_DISABLE_TFTP disables TFTP
  - CURL_DISABLE_IMAP disables IMAP
  - CURL_DISABLE_POP3 disables POP3
  - CURL_DISABLE_SMTP disables SMTP

- ./configure --disable-shared --prefix=/home/pi/libs --with-ssl --disable-ftp \
--disable-ldap --disable-ldaps --disable-rtsp --disable-proxy --disable-dict \
--disable-telnet --disable-tftp --disable-pop3 --disable-imap --disable-smtp \
--disable-gopher --disable-sspi --disable-smb --disable-smbs
