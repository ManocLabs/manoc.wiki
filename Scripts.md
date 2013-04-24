### manoc_dump.pl
Used to dump/restore data from/to the back-end. There are two main options that control the behaviour of the script:
* _--save [tarname.tar.gz]_ Dump the database content to a number of files,  usually one per table, in YAML format (a data serialization format). 
* _--load \<tarname\>.tar.gz_ 