
The Shell engine contains a platform for developing apps which run in a shell environment. App commands registered with this engine can be called on the command line with appropriate arguments or run in an interactive mode.

## Running the Shell Engine
The Shell engine is invoked using the run_shell script. This script is located in the shell subdirectory of the scripts area.

## Help
To get documentation use the help command:


```bash
  $ run_shell.sh /tank/root/  help

Usage: run_shell.py <command> [options]
Commands available in all environments:
    list - lists commands registered in current environment.
    help - print this message. If called with a command as a second argument,
           the doc-string for the command is displayed.


Options:
  -h, --help            show this help message and exit
  -i, --interactive     Run in interactive mode.
  -w WORK_PATH, --work-path=WORK_PATH
                        Path to use in setting the engine's context. Defaults
                        to current working directoty.

```


## Arguments
Arguments after the initial command which are not part of the optional flagged arguments will be passed along to the command specified. Arguments containing a single '=' will be treated as key-word argument. Argument values containing comma's will be converted to lists of strings before being passed along.

```shell
  $ run_shell.sh /tank/root/  print_args  foo,bar,bang  param_2=king

param_1:  ['foo', 'bar', 'bang']
param_2:  king
```

## Context
The context for the engine will be determined by the current working directory, unless the work path option is used.


## Interactive mode
When run in interactive mode, a python shell is opened with the environment of the engine. Engine and app attributes and methods are available, as are any arguments given. 


```bash
  $ run_shell.sh /tank/root/  publish_file -i arg_1 arg_1 key=value

##################################
#                                #
#     Tank interactive mode.     #
#                                #
##################################
See 'command_names' variable for a list of app commands registered with this engine.
See 'args' variable for aruments.
See 'kwargs' variable for keyword arguments.


  >>> print command_names
['print_args', 'publish_file']

  >>> print args
('arg_1', 'arg_1')

  >>> print kwargs
{'key': 'value'}

  >>> self.apps.keys()
['tk-shell-publish', 'tk-shell-example']

  >>> self.context
<Tank Context: {'type': 'Project', 'id': 4, 'name': 'Demo Project'} {'type': 'Asset', 'id': 3, 'name': 'Cat_marine_shooting_side'} {'type': 'Step', 'id': 10, 'name': 'Model'} None>

  >>> help(print_args)

Help on method return_args in module 9f2a8c23109d463cbbd0ef57f125d3cf:

return_args(self, param_1, param_2='default') method of 9f2a8c23109d463cbbd0ef57f125d3cf.ExampleApp instance
    Prints args passed in.
    
    :param param_1: A really great parameter.
    :param param_2: (Optional) Not as good parameter.
(END) 

  >>> print_args(args[0])
param_1:  arg_1
param_2:  default

```

 
