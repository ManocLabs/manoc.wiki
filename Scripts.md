### manoc_netwalker.pl
### manoc_arpsniffer.pl
### manoc_archiver.pl
### manoc_backup.pl

***

### manoc_create_ddl.pl

### manoc_dump.pl
Used to dump/restore data from/to the back-end. There are two main options that control the behaviour of the script:
* _--save [tarname.tar.gz]_ Dump the database content to a number of files,  usually one per table, in YAML format (a data serialization format). 
* _--load \<tarname\>.tar.gz_ 

### manoc_initdb.pl
Initialize the database with defaults values for:
* username (_admin_) and password (_admin_) for admin user
* Default VLAN (VLAN 1)
* Default IPv4 subnet (that ranges from 0.0.0.0 to 255.255.255.255)

***

### manoc_ipagent.pl
### manoc_snarewin_agent.pl
### manoc_dhcp_agent.pl