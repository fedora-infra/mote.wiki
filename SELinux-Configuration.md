A couple SELinux booleans need to be changed in order to allow `mote` the correct access to the folders it needs.

Allow access to meeting logs/minutes:
`chcon -t httpd_sys_content_t /srv/web/meetbot` (change `/srv/web/meetbot` with your MeetBot log location)

Allow `httpd` access to memcached:
`setsebool -P httpd_can_network_memcache 1`
