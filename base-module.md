The pyro.base package init file contains the most basic functions, classes, type definitions, and value definitions - those that are needed by all sub-modules, as well as additional packages planned for inclusion in the pyro project.

# Functions

### `config (path, data=None)`
The config function reads and writes JSON data from text files on disk. If the second argument 'data' is specified, it must be a python object to be written to the file specified by the first argument, 'path'. If the second argument is not included, the file at 'path' will be read, parsed, and returned as a python object.

**Example:**
    from pyro import base
    
    # write dict to config file as JSON
    base.config('options.conf', {'option1': 9, 'option2': [1,2,3,4]})
    
    # read the data back from the file
    options = base.config('options.conf')
    

**NOTES:**
When reading, the config function can parse text files in the form of the python text representation of a python object (such as dict, array, string, integer, etc...) This is very convenient if you want to include comments in your config files. Note also that when config() writes data, the result is a pure JSON text file so the comments will be lost and python symbols such as 'None' and 'true' will be converted to their JSON equivalent (eg..., 'null', 'true', etc...)



### `create (conf, *args, **kwargs)`

The config function returns an object as specified by arguments and keyword args. There are several ways to use create, some of which are documented by example below.

#### create by string description
The create function can accept a string description of a class as the 'conf' argument, and any additional required arguments (as well as keyword args).

**Example** - create a Path object that points to the parent directory:

    from pyro import base
    p = base.create('pyro.base.Path', '..')
    print (p.path) # print the parent directory's path


#### create with config dict
The 'conf' argument may also be a python dict containing a 'type' key and (optionally) 'args' and 'kwargs' keys, which will be passed to the given object's constructor when it's created.

**Example** - Create an object given a configuration dict:

    from pyro import base
    conf = dict(type='pyro.base.Path', args=['../..'])
    gp = base.create(conf)
    print (gp.path) # print the grandparent's path


#### create with config file path
If the 'conf' argument is a string that represents the path to an existing file, that file will be taken as a config file. Config files given to the create() function should be the JSON (or python) text representation of a dict with keys 'type', 'args', and 'kwargs' (see above).

**Example** - Create an object given a configuration file path

    from pyro import base
    
    # write a config file for the sake of this example
    conf = dict(type='pyro.base.Path', args=['../..'])
    base.config('test.conf', conf)
    
    # create the object given config file path
    gp2 = base.create('test.conf')
    print (gp2.path) # print the grandparent's path


#### create in other ways
Built-in python classes can also be created.

**Example**

    from pyro import base
    
    # create by string...
    print (base.create('str', "this is a string!"))
    
    # ...could be handy in a config file
    conf = dict(type="datetime.timedelta", kwargs=dict(hours=9, minutes=4))
    print (base.create(conf))


IMPORTANT NOTE:
Although it's technically possible to pass a type (rather than a string) as the 'conf' argument, this should be strictly avoided in code because it will interfere with some important features that are coming soon.



# Type Related Functions

### typestr(x)

Returns a string in format 'package.module.class' for the given type or object, 'x'.

### isproxy(x):

Returns True if the given object 'x' is a proxy, else False.

### proxify(o):

Return argument 'o' if it's a proxy, else create and return a proxy to o.

