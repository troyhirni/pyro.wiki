The pyro.base package init file contains the most basic functions, classes, type definitions, and value definitions - those that are needed by all sub-modules, as well as additional packages planned for inclusion in the pyro project.

# Functions

## config (path, data=None)
The config function reads and writes JSON data from text files on disk. If the second argument 'data' is specified, it must be a python object to be written to the file specified by the first argument, 'path'. If the second argument is not included, the file at 'path' will be read, parsed, and returned as a python object.

Example: Write config

    from pyro import base
    
    # write dict to config file as JSON
    base.config('options.conf', {'option1': 9, 'option2': [1,2,3,4]})
    
    # read the data back from the file
    options = base.config('options.conf')
    
