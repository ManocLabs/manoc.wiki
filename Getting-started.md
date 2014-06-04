To start a minimal manoc "server"
* copy contrib/manoc.conf-sample as manoc.conf 
* edit the Model::ManocDB to use a sqlite database 

        <"Model::ManocDB">
         connect_info DBI:SQLite:dbname=manoc.db
         connect_info manoc
         connect_info manoc
        </"Model::ManocDB">

* create database and tables
 `perl script/manoc_create_ddl.pl --backend=SQLite | sqlite3 manoc.db`
* init the database
 `perl script/manoc_initdb.pl`
* run the test server
 `perl script/manoc_server.pl`

The initial account is admin with password "admin"

Don't forget to setup, and run with cron, scripts needed to get work Manoc!
See Scripts page on this Wiki.