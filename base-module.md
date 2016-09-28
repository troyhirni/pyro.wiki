The pyro.base package init file contains the most basic functions, classes, type definitions, and value definitions needed by most or all modules within the base package, as well as additional packages planned for inclusion in the pyro project. This organization will (hopefully) help facilitate key strategies, including: use of unicode text, JSON as a storage and transmission format, and detail-rich exception information across the entire project.

Contents:
 * [Functions](#functions)
 * [Type-related Functions](#type-related-functions)
 * [Debug Functions](#debug-functions)
 * [Classes](#classes)


# Functions

###### `config (path, data=None)`
The config function reads and writes JSON data from text files on disk. If the second argument 'data' is specified, it must be a python object to be written to the file specified by the first argument, 'path'. If the second argument is not included, the file at 'path' will be read, parsed, and returned as a python object.

    from pyro import base
    
    # write dict to config file as JSON
    base.config('options.conf', {'option1': 9, 'option2': [1,2,3,4]})
    
    # read the data back from the file
    options = base.config('options.conf')
    

**NOTES:** 
When reading, the config function can parse text files in the form of the python text representation of a python object (such as dict, array, string, integer, etc...) This is very convenient if you want to include comments in your config files. Note also that when config() writes data, the result is a pure JSON text file so the comments will be lost and python symbols such as `None` and `True` will be converted to their JSON equivalent (eg..., `null`, `true`, etc...)

***


###### `create (conf, *args, **kwargs)`

The create function returns an object as specified by arguments and keyword args. There are several ways to use create, some of which are documented by example below.


##### create by string description
The create function can accept a string description of a class as the 'conf' argument, and any additional required arguments (as well as keyword args).

    # Create a Path object that points to the parent directory:
    from pyro import base
    p = base.create('pyro.base.Path', '..')
    print (p.path) # print the parent directory's path
    

##### create with config dict
The 'conf' argument may also be a python dict containing a 'type' key and (optionally) 'args' and 'kwargs' keys, which will be passed to the given object's constructor when it's created.

    # Create an object given a configuration dict:
    from pyro import base
    conf = dict(type='pyro.base.Path', args=['../..'])
    gp = base.create(conf)
    print (gp.path) # print the grandparent's path
    

##### create with config file path
If the 'conf' argument is a string that represents the path to an existing file, that file will be taken as a config file. Config files given to the create() function should be the JSON (or python) text representation of a dict with keys 'type', 'args', and 'kwargs' (see above).

    # Create an object given a configuration file path:
    from pyro import base
    
    # write a config file for the sake of this example
    conf = dict(type='pyro.base.Path', args=['../..'])
    base.config('test.conf', conf)
    
    # create the object given config file path
    gp2 = base.create('test.conf')
    print (gp2.path) # print the grandparent's path
    

##### create in other ways
Built-in python classes can also be created.
    
    # Example: create built-in objects using base.create()
    from pyro import base
    
    # create by string...
    print (base.create('str', "this is a string!"))
    
    # ...could be handy in a config file
    conf = dict(type="datetime.timedelta", kwargs=dict(hours=9, minutes=4))
    print (base.create(conf))
    

**IMPORTANT NOTE:**
Although it's technically possible to pass a type (rather than a string) as the 'conf' argument, this should be strictly avoided in code because it will interfere with some important features that are coming soon.



# Type-Related Functions

###### `typestr(x)`

Returns a string in format 'package.module.class' for the given type or object 'x'.


###### `isproxy(x)`

Returns True if the given object 'x' is a proxy, else False.


###### `proxify(o)`

Return argument 'o' if it's a proxy, else create and return a proxy to o.



# Debug Functions


###### `debug(debug=True, showtb=False)`

Pyro exceptions typically pack as much data as possible into a dict to facilitate more informative debugging and logging messages as well as a control/sense/response style of analysis and reaction. Unfortunately, python's default exception handling doesn't display this style of error information in an easy-to-read way, so an optional exception handling hook is included in the base module to help with debugging in the interpreter.

The debug function controls a specialized debug hook that shows uncaught exceptions in a nice format. Call `debug(True)` to start using the base module's debug hook, and `debug(False)` to go back to normal. If second argument showtb is True, a traceback will be printed after debug data is displayed by the exception hook.


###### `tracebk()`

Return current exception's traceback as a list.


###### `xdata(rdata={}, **k)`

The xdata function is intended for use within an except clause. It's job is to package built-in exception data along with additional data in a dict that can be used by the software for self-analysis.  It merges any given keyword args, exception type, args, and traceback values with the given dict 'rdata', placing all information into a new dict suitable for display by the Debug class, then returns the dict.



# Classes

With the exception of Path, the classes defined in the base module are generally intended for support functionality.


## `Path(object)`

The base.Path class represents a file system paths, providing information about the path's object and facilitating the opening, reading, and writing of files. To create a Path object, pass a full or partial path to the `Path()` constructor.

    from pyro import base
    myPath = base.Path("~/Documents/mystuff.txt")
    

###### `parent property`

The parent property returns the absolute path of this object's parent directory.

    from pyro import base
    myPath = base.Path("~/Documents/mystuff.txt")
    print (myPath.parent)
    

###### `path property`

The path property returns the absolute path set for this Path object. The path of an object may be changed by setting the path property. If indicated, 

    print  (myPath.path)
    myPath.path = myPath.parent
    print  (myPath.path)
    

###### `exists(self, path=None)`

Returns True if the path of this Path object exists in the file system, else False. If a 'path' argument is included, the given path is checked instead. If the path is relative, it is checked relative to this Path object's current path.


###### `isfile(self, path=None)`

Returns True if path is a directory.


###### `isdir(self, path=None)`

Returns True if path is a directory.


###### `islink(self, path=None)`

Returns True if 'path' is a symbolic link.


###### `ismount(self, path=None)`

Returns True if 'path' is a mount point.


###### `touch(self, path=None, times=None)`

Touch file at 'path'. Argument 'times' applies to os.utime().


###### `merge(self, path)`

Returns the given 'path' relative to self.path.



###### `open(self, mode='r', **k)`

Open file at self.path with codecs.open(), or with the built-in `open` function if 'mode' includes a 'b'. All kwargs are passed for either option, so use only those that are appropriate to the given mode.

IMPORTANT:
 * Returns an open file pointer; Close it when you're done. 
 * To read binary data: `theFile.read(mode="rb")`
 * To read unicode text: `theFile.read(encoding="<encoding>")`
 * To write binary data: `theFile.write(theBytes, mode="wb")`
 * To write unicode text: `theFile.write(s, encoding="<encoding>")`

With mode "r" or "w", codecs automatically read/write the BOM where appropriate (assuming you specify the right encoding). However, if you have text to save as encoded bytes, you can do the following so as to save BOM and bytes as encoded:

    theFile.write(theBytes, mode="wb")

This insures that byte string (already encoded) are written "as-is", including the BOM if any, and can be read by:

    s = theFile.read(encoding="<encoding>")


###### `reader(self, mode="r", **k)`

Open file at self.path and return a `Reader` object.


###### `writer(self, mode="w", **k)`

Open file at self.path and return a `Writer` object.

###### classmethod `expand(cls, path=None, **k)`

Returns an absolute path for the given argument 'path'.

Keyword argument 'affirm' provides control over actions to be taken if the given path is invalid. Valid options are:
 * checkpath - **default**; raise an exception if parent path does not exist.
 * checkdir - raise if full given path does not exist.
 * makepath - create parent path as directory if none exists.
 * makedirs - create full path as directory if none exists.
 * touch - create a file at the given path if none exists.

To ignore all validation, pass affirm=None.



## `Stream(object)`

The `Stream` class is the base for the `Reader` and `Writer` classes, which are returned by `Path` objects' `reader()` and `writer()` methods. `Stream` objects automatically close their stream when deleted. These classes are intended strictly as a way to ensure open file pointers returned by `reader()` and `writer()` methods get closed after use.

###### `stream property`

Returns the stream object.

###### `close(self)`

Close the stream object.


## `Reader(Stream)`

###### `read(self, *a)`

Calls the stream method passing any arguments along. Specify a positive integer value to read only a given number of bytes.


## `Writer(Stream)`

###### `write(self, data)`

Write the given data to this stream at its current position.




###### `Config(Path)`

To create a Config object, pass the path to a configuration file and any keyword arguments that should be used to open the file.

    confObject = base.Config("config.json", encoding='utf-8')


###### `write(self, data)`

Write the given 'data' to this object's file path as JSON.


###### `read(self)`

Read config from this object's file path. Config files must contain the Python or JSON text representation of a simple python object (typically `dict`).




## `JSONDisplay(json.JSONEncoder)`

`JSONDisplay` handles unparsable types by returning their representation to be stored as a string. It's used by config to format output when writing JSON config files, and will be used by many forthcoming modules.




## `Factory(object)`

The `Factory` class is used by the create function to create objects. It's typically best to use the `create()` method to generate any object you need, but in some cases it may be preferable to use a `Factory` object instead.

Create a `Factory` object by passing the type of object as a string or python type, along with any arguments and keyword args necessary.

    # store a factory object as a variable
    f = base.Factory('package.module.class', arg1, arg2, kwarg1='some value')

Alternately, a `Factory` may be created by passing a python dict with keys 'type' (which is required) and 'args' and 'kwargs' (if required or desired).

    # type is always required, but the optional args might be important to add
    f = base.Factory(dict(type="str", args=["Hello, World!"]))

By either method, it's advisable to specify type as a string, rather than by passing an actual type.


###### `type property`

Returns the object type that this factory will generate. Read-only.


###### `create(self, *args, **kwargs)`

The `create()` method loads a module (if necessary), then creates and returns an object as described by constructor arguments and keyword args. If arguments and/or keyword args are given here, they will replace the arguments and/or kwargs specified to the constructor. 



###### ` __call__(self, *a, **k)`

It might be convenient to use a factory object's `__call__()` method rather than create. There is no functional difference.
