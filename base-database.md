The `base.database` module defines a simple `Database` class intended to facilitate support of a variety of DBMS without changing python code.


## `Database(object)`

There are several ways to create a `Database` object. The simplest way is to pass a 'path' keyword argument to the class constructor:

    from pyro.base import database
    db = database.Database(path="path/to/database.db")

This will create an Sqlite3 database at the specified path (if one doesn't already exist). You can specify the module if you like by including that using the 'mod' keyword argument.

    from pyro.base import database
    db = database.Database(mod='sqlite3', path='test.db')


>>> Under construction... more to come.

###### `open(self)`

    db.open()






## External Links

* <https://www.python.org/dev/peps/pep-0249/>
* <https://wiki.python.org/moin/ODBC>
* <https://wiki.python.org/moin/MySQL>

