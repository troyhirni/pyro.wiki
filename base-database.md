The `base.database` module defines a simple `Database` class that covers DB API 2.0 methods. It's primary purpose is to facilitate support for a variety of DBMS without changing python code by separating all SQL statements into a configuration file. This is not required, though, and traditional methods are included as they're helpful for development.


## `Database(object)`

The simplest way to create a `Database` object is to pass a 'path' keyword argument to the class constructor:

    from pyro.base import database
    db = database.Database(path="path/to/database.db")

This will create an sqlite3 database at the specified path (if one doesn't already exist). You can specify the module by including that using the 'mod' keyword argument. The specified module must implement the DB API 2.0.

    from pyro.base import database
    db = database.Database(mod='sqlite3', path='test.db')

These examples are useful in simple situations such as for temporary use in the interpreter or for quick one time use scripts, but are not recommended for use in an application intended for distribution.

The purpose of the base.database module is to provide a way to write python code without being limited to the sql syntax requirements of any given DBMS. To facilitate this, the recommended argument for the Database constructor is a python dict specifying the module, a file system path (if necessary), any additional arguments required by the dbms, and a set of sql queries for creating and using the database.

    from pyro.base import database
    
    # CONFIG DICT
    dbconfig = {
      # module
      'mod' : 'sqlite3',
      
      # path to database file
      'path' : "~/myapp/data/myappdb.sqlite3",
      
      # sql queries suitable to the given module
      'sql' : {
        'create' : [
          "create table myTable (racehorse, wins)",
          "create unique index myIndex on myTable (racehorse)" 
        ],
        'op' : {
          "add-horse" : "insert into myTable values (%, %)",
          "set-wins" : "update myTable set wins = % where racehorse = %"
        }
      }
    }
    
    # CREATE OBJECT
    db = database.Database(dbconfig)
    
This example will work just as well if the configuration is specified as the file path to a text file representing the same data structure in JSON or python format.

    # ...where db.conf contains the JSON representation of the above example's dict.
    db = database.Database("~/myapp/config/db.conf")

The use of such text file database configurations will allow applications to work with a variety database management systems without specializing python code for each. By allowing a dict to be passed directly, a database configuration can be extracted from a more general application config file.

    from pyro import base 
    
    # import full application config from a file
    appconfig = base.config("~/myapp/config.json")
    
    # extract the db config from the app config file's dict
    dbconfig = appconfig['dbconf']
    
    # now use it to create the app's database
    from pyro.base import database
    db = database.Database(dbconfig)
    


### Properties
		
		
###### active
Returns True if the database object's connection is open, else False.

        if not db.active:
            db.open()

		
		
###### con
Returns the database object's connection if it's open (active), else None.

        # get the object's DB API 2.0 connection object
        db_connection = db.con
        
		
		
###### mod
Returns the module this database object uses.

        # find out how thread-safe a module's databases are
        print (db.mod.threadsafety)
        
	
		
###### modname
Returns the name of the module this database object uses.
		
		
###### path
Returns the path to the database file if the DBMS uses a database file, else None.
		
		
###### sql
Returns a dict containing sql statements this database object uses.


###### op
Returns a dict containing operational sql statements this database object uses.

        # view an operational sql statement string by name
        print (db.op['add-horse'])
        


### Methods



###### `open(self)`

Open the database as configured.


###### `close(self)`

Close the database.


###### `execute(self, *args)`

Covers the module's `execute()` method, passing any arguments along.


###### `executemany(self, *args)`

Covers the module's `executemany()` method, passing any arguments along.


###### `cursor(self)`

Covers the module's `cursor()` method.


###### `commit(self)`

Covers the module's `commit()` method.


###### `rollback(self)`

Covers the module's `rollback()` method.


###### `execute(self, *args)`

Covers the module's `execute()` method.


###### `executemany(self, *args)`

Covers the module's `executemany()` method.


###### `cursor(self)`

Covers the module's `cursor()` method.


###### `commit(self)`

Covers the module's `commit()` method.


###### `rollback(self)`

Covers the module's `rollback()` method.
    


### Methods - Mid-Level


###### `query(self, sql, *args)`
		
Execute query with given args; Rollback on error.	


###### `qmany(self, sql, *args)`
		
Just like query, but uses executemany.

*Equal to:*
        try:
            return self.executemany(sql, *args)
        except Exception:
            if not self.active:
                raise Exception('db-inactive', self.xdata())
            self.__rollback()
                raise Exception('db-query-err', self.xdata(sql=sql))
    


### Methods - High Level


###### `qlist(self, sql, *args)`

Execute list of query strings. On error, rollback.


###### `opq(self, sql, *args)`

Pass query name as defined in config in the 'op' section, and any arguments required by the query; Executes the query and  returns a cursor.


###### `ops(self, sql, *args)`

Execute a list of queries specified by an op name. This only applies to op values that are lists of queries to execute. On error, rollback.
    


### Methods - Other


###### `qlist(self, sql, *args)`

Return a dict containing debug information.



---



## External Links

* <https://www.python.org/dev/peps/pep-0249/>
* <https://wiki.python.org/moin/ODBC>
* <https://wiki.python.org/moin/MySQL>

