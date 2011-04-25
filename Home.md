Welcome to the manoc wiki!

Work in progress

## Testing the GUI
* create and edit manoc.conf (use contrib/manoc.conf-sample)

        <"Model::ManocDB">
         connect_info DBI:SQLite:dbname=manoc.db
         connect_info manoc
         connect_info manoc
        </"Model::ManocDB">

* `perl script/manoc_create_ddl.pl --backend=SQLite | sqlite3 manoc.db`
* `perl script/manoc_server.pl`