Welcome to the Manoc wiki!

Manoc is a web-based network monitoring/reporting platform designed for moderate to large networks. 

Here are some information it can retrieve and store:

* connection data from network devices via SNMP
* ethernet/ip address pairings via a sniffer agent
* dhcp leases/reservations using a lightweight agent for ISC DHCPD based servers
* windows domain logons using an agent for syslog-ng to trap snare generated syslog messages

Data is stored using a SQL database for scalability and speed. 

It's written in Perl using Catalyst, DBIx::Class, Moose and SNMP::Info

This is Manoc 2.0, our community release, still in beta state.