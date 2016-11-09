Note: the docs are being adapted to Manoc 3

# A minimal manoc "server"

* install dependencies using cpanm `cpanm -n --installdeps . --with-feature=sqlite` 
* create database and tables
 `perl script/manoc_create_ddl.pl --backend=SQLite | sqlite3 manoc.db`
* init the database
 `perl script/manoc_initdb.pl`
* run the test server
 `perl script/manoc_server.pl`

The initial account is admin with password "admin"

If you want to enable full SNMP and sniffer features please check our maint/vagrant-setup.sh script.

# Architecture
                                   +------------+
     +------------+                |  Archiver  |
     | Arpsniffer |------+  +------+   Script   |
     +------------+      |  |      +------------+
                         |  |
                         v  v      +-----------+
     +------------+    +------+    |           |
     |  Netwalker |    |      |    |   Web UI  |
     |   Daemon   |--->|  DB  |<---+           |
     +--+------+--+    |      |    +-----------+
        |      |       +------+    |  Rest WS  |
        |SNMP  |                   +-----------+
        |SSH   |                    ^         ^
        |etc.. |                    |         |
        |      |                    |         |
        v      v                +---+---+ +---+----+
    Devices  Servers            | DHCPD | | Syslog |
                                | Agent | | Agent  |
                                +-------+ +--------+





