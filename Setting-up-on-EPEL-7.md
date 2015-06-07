To set up `mote` on EPEL 7, you must make a tweak to `config.py`. The default configuration will not work correctly.

In `/etc/mote/config.py`, change the memcached host from `127.0.0.1` to `127.0.0.1:11211` (or your host:port combination, depending on what your setup is). The port must be specified in order for `mote` to work on EPEL 7.