# Intro

In this tutorial, we will be creating a custom CANToolz module that will sniff a CAN message from the bus and replace its value if it matches a specific payload. After replacing the value, the module will send the modified CAN message back to the bus.

There are two custom locations where we **MAY** create our custom module:
1. In any directory that we will specify to CANToolz via the option `--modules` (or `-m`)
2. In our `~/.cantoolz/modules` user dotfile directory

CANToolz modules related to I/O operations (such as supporting hardware devices) **SHOULD** be placed under an `io` sub-directory (e.g. `modules/io/`). CANToolz modules related to CANToolz's virtual car **SHOULD** be placed under a `vircar` sub-directory (e.g. `modules/vircar/`).

In our case, our custom module will be located under `~/.cantoolz/modules/`.

# Module skeleton

A CANToolz module **MUST** follow a few rules to work properly. Each rule will be explained in this tutorial.

## Naming convention

We create our file under `~/cantoolz/modules/` and **SHOULD** name it with a verb describing its purpose. In our case, we will create a file named `tamper.py`, since its purpose is to replace a specific CAN message with another message:
```bash
$ mkdir -p ~/.cantoolz/modules
$ touch ~/.cantoolz/modules/tamper.py
```

The file **MUST** implement a class inheriting from `cantoolz.module.CANModule`. The new class **MUST** be have the same name as the file:
```python
from cantoolz.module import CANModule


class tamper(CANModule):

    name = 'Tamper custom module'
    help = """

    This custom module implements a quick tamper feature for replacing a specific CAN message value with anothero one.

    Init parameters example:

        - 'old_value': '00001111'  # String to match
        - 'new_value': '11110000'  # String to replace with

    """
    version = 0.1

```

The module has several class attributes to provide metadata information to the user. For instance we **MAY**:
- specify a name for our module by overriding the `name` class attribute
- specify a help message with information about the module parameters by overriding the `help` class attribute
- specify a version number by overriding the `version` class attribute

## Module methods

CANToolz modules have several special functions that will be called by the engine. Our custom module **MAY** implement each of them. If those special functions are not overridden, the ones from the `CANModule` class will be called instead (which do nothing by default).

### `do_init`

The `do_init` special method is called when CANToolz loads the module and instantiate the class. It can be used to register commands, set default values, etc.

By default, CANToolz modules are active and will start doing their business when we start CANToolz. In our case, it might be better to disable the tamper module by default to only perform tampering when we decide to. To do that, we will use the `_active` class attribute.

In addition, we will implement one module command:
+ `cmd_tamper`, which will allow us to configure the CAN message data we want to modify and its new value once tampered

Module commands **MUST** be added to the class attribute `commands`, where the key represents the command to type in the CLI for instance. The command callback function **MUST** accepts two arguments, where the second one is the one specified by the user (via the web UI for instance).

```python
from cantoolz.module import CANModule, Command


class tamper(CANModule):

    # [ . . . ]

    def do_init(self, params):
        """Function to initialize the module before doing any actual work."""
        self._active = False  # Module deactivated by default.
        self._old_value = params.get('old_value', '11111111').encode('utf-8')
        self._new_value = params.get('new_value', '42424242').encode('utf-8')
        self.commands['tamper'] = Command('Tamper configuration', 1, '<target data> <new data>', self.cmd_tamper, True)
        return 0

    def cmd_tamper(self, def_in, args):
        """Tamper command to update the tampering configuration.

        :param str args: Parameters of the command
        """
        # args will have the form like '11223344 44332211', where 11223344 is the value we want to tamper with and
        # 44332211 the value once we have tampered with the message.
        old_value, new_value = args.split(' ')
        self._old_value = old_value.encode('utf-8')
        self._new_value = new_value.encode('utf-8')
        return 'New tampering configuration {}: {}'.format(old_value, new_value)
```

By default, `CANModule` implements two module commands, `get_status` and `do_activate`, which respectively returns the status of the module and activate/deactivate the module.

### `do_start`

The `do_start` special method is called just before starting data processing. It can be used by an I/O hardware module to open the serial bus for instance. In our case, we do not need to implement it.

### `do_effect`

The `do_effect` special method is called during the data processing phase. Since our module will tamper the data on the bus, we will implement it. For our purpose, we will read CAN messages being sent on the bus and check their data. If the data matches `_old_value`, then it will modify its value with `_new_data` and send it back to the bus.

```python
class tamper(CANModule):

    # [ . . . ]

    def do_effect(self, can, args):
        """Function to perform an action during the processing.

        :param cantoolz.can.CANSploitMessage can: The CAN message in the pipe.
        :param dict args: The action arguments as configured in the configuration file.

        :return: CAN message after effect has been applied.
        :rtype: cantoolz.can.CANSploitMessage
        """
        if can.CANData:  # The CAN message contains data
            if self._old_value in can.CANFrame.frame_raw_data:
                # Tamper with the CAN message by replacing the original value with ours.
                can.CANFrame.frame_raw_data = can.CANFrame.frame_raw_data.replace(self._old_value, self._new_value)
        return can
```

The special function `do_effect` **must** return a `cansploit.can.CANSploitMessage` to allow the other modules to perform their actions.

### `do_stop`

The `do_stop` special method is called just after finishing the data processing phase. It can be used by an I/O hardware module to close the communication channel for instance. In our case, we do not need to implement it.

### `do_exit`

The `do_exit` special method is called when CANToolz is exiting. It can be used by an I/O hardware module to close the serial bus for instance. In our case, we do not need to implement it.

Everything put together, we have the following custom module:
```python
from cantoolz.module import CANModule, Command


class tamper(CANModule):

    name = 'Tamper custom module'
    help = """

    This custom module implements a quick tamper feature for replacing a specific CAN message value with anothero one.

    Init parameters example:

        - 'old_value': '00001111'  # String to match
        - 'new_value': '11110000'  # String to replace with

    """
    version = 0.1

    def do_init(self, params):
        """Function to initialize the module before doing any actual work."""
        self._active = False  # Module deactivated by default.
        self._old_value = params.get('old_value', '11111111').encode('utf-8')
        self._new_value = params.get('new_value', '42424242').encode('utf-8')
        self.commands['tamper'] = Command('Tamper configuration', 1, '<target data> <new data>', self.cmd_tamper, True)
        return 0

    def cmd_tamper(self, def_in, args):
        """Tamper command to update the tampering configuration.

        :param str args: Parameters of the command
        """
        # args will have the form like '11223344 44332211', where 11223344 is the value we want to tamper with and
        # 44332211 the value once we have tampered with the message.
        old_value, new_value = args.split(' ')
        self._old_value = old_value.encode('utf-8')
        self._new_value = new_value.encode('utf-8')
        return 'New tampering configuration {}: {}'.format(old_value, new_value)

    def do_effect(self, can, args):
        """Function to perform an action during the processing.

        :param cantoolz.can.CANSploitMessage can: The CAN message in the pipe.
        :param dict args: The action arguments as configured in the configuration file.

        :return: CAN message after effect has been applied.
        :rtype: cantoolz.can.CANSploitMessage
        """
        if can.CANData:  # The CAN message contains data
            if self._old_value in can.CANFrame.frame_raw_data:
                # Tamper with the CAN message by replacing the original value with ours.
                can.CANFrame.frame_raw_data = can.CANFrame.frame_raw_data.replace(self._old_value, self._new_value)
        return can
```

# CANToolz configuration file

Now that our module has been created, we will create a configuration file to describe a scenario using it. We will configure a custom scenario to test if our custom module works as intended, with a pipe such as:
```text
[ io/fakeIO ] -- (generate CAN message) --> [ tamper ] -- (tampered CAN message) --> [ analyze ]
```

We can create the configuration file wherever we want. To keep things easy, we will create ours in the current directory:
```bash
$ touch can_tamper.y
```

First we **MUST** list the modules used by our scenario in the `modules` dictionary, with their configuration:
```python
modules = {
    'io/hw_fakeIO': {},
    'tamper': {'old_value': '12121212'},
    'analyze': {}
}
```

In this configuration, we changed the default `old_value` from `11111111` to `12121212` for our tamper module.

Then, we **MUST** describe the scenario by writing the actions that CANToolz must follow in the `actions` list:
```python
actions = [
    {'hw_fakeIO': {'action': 'write'}},
    {'tamper': {}},
    {'analyze': {}}
]
```

Everything put together, we have the following scenario configuration:
```python
modules = {
    'io/hw_fakeIO': {},
    'tamper': {'old_value': '12121212'},
    'analyze': {}
}

actions = [
    {'hw_fakeIO': {'action': 'write'}},
    {'tamper': {}},
    {'analyze': {}}
]
```

# Testing our module

## Using the CLI

We can see that our custom module is now available in CANToolz:
```bash
$ cantoolz --list-modules       


   _____          _   _ _______          _
  / ____|   /\   | \ | |__   __|        | |
 | |       /  \  |  \| |  | | ___   ___ | |____
 | |      / /\ \ | . ` |  | |/ _ \ / _ \| |_  /
 | |____ / ____ \| |\  |  | | (_) | (_) | |/ /
  \_____/_/    \_\_| \_|  |_|\___/ \___/|_/___|



List of available modules (total 27):
	. . .
	replay               - Replay module (from: /usr/local/lib/python3.6/site-packages/CANToolz-3.6.1-py3.6.egg/cantoolz/modules)
	tamper               - Tamper custom module (from: /home/depierre/.cantoolz/modules)
	io/hw_CAN232         - CAN232 Serial LAWICEL (from: /usr/local/lib/python3.6/site-packages/CANToolz-3.6.1-py3.6.egg/cantoolz/modules/io)
	. . .
```

We can now test our custom module with our test scenario using the following command:
```bash
$ cantoolz -g c -c can_tamper.py


   _____          _   _ _______          _
  / ____|   /\   | \ | |__   __|        | |
 | |       /  \  |  \| |  | | ___   ___ | |____
 | |      / /\ \ | . ` |  | |/ _ \ / _ \| |_  /
 | |____ / ____ \| |\  |  | | (_) | (_) | |/ /
  \_____/_/    \_\_| \_|  |_|\___/ \___/|_/___|



CANToolz prompt.   Type help or ? to list commands.

>> view
Loaded queue of actions (total 3):

ID            Module        Parameters                        Active        
--------------------------------------------------------------------
(0)           hw_fakeIO     {'action': 'write', 'pipe': 1}    True          
              ||                                                            
              ||                                                            
              \/                                                            
(1)           tamper        {'pipe': 1}                       False         
              ||                                                            
              ||                                                            
              \/                                                            
(2)           analyze       {'pipe': 1}                       True 
```

Let's start the scenario, send a CAN message with `hw_fakeIO` and check that it has been properly received by `analyze`:
```bash
>> start
CANToolz engine started: True
>> help 0

Module hw_fakeIO: test I/O


    This module using for fake reading and writing CAN messages.
    No physical canal required. Used for tests.

    Init parameters example:

    Module parameters:
      action - read or write. Will write/read to/from bus
      pipe -  integer, 1 or 2 - from which pipe to read or write
          If you use both buses(and different), than you need only one pipe configured...

          Example: {'action':'read','pipe':2}

    

Console commands:

	S 		 - Current status

	s 		 - Stop/Activate current module

	t  <cmd> 		 - Send direct command to the device, like 13:8:1122334455667788

>> cmd 0 t 13:8:3132313231323132
hw_fakeIO: CMD: 13:8:3132313231323132
Response: 
>> help 2

Module analyze: Service discovery, statistic and analysis


    This module doing statistic for found CAN messages, putting into STDOUT or file (text/csv).
    Good to see anomalies, behaviour and discovery new IDs

    Init parameters: NONE

    

Console commands:

	S 		 - Current status

	s 		 - Stop/Activate current module

	p [index]		 - Print current table
[ . . .]
	c 		 - Clean table, remove buffers
[ . . .]

>> cmd 2 p
Response: 
BUS          ID     LENGTH    MESSAGE             ASCII       DESCR    COUNT
hw_fakeIO    0x1    8         3132313231323132    12121212             1
```

Now let's activate the `tamper` module, clear the `analyze` tables, resend the same message and see what happens:
```bash
>> help 1

Module tamper: Tamper custom module


    This custom module implements a quick tamper feature for replacing a specific CAN message value with anothero one.

    Init parameters example:

        - 'old_value': '0000'  # String to match
        - 'new_value': '1111'  # String to replace with

    

Console commands:

	S 		 - Current status

	s 		 - Stop/Activate current module

	tamper <target data> <new data>		 - Tamper configuration

>> cmd 1 s
Response: Active status: True
>> cmd 2 c
Response: Buffers cleaned!
>> cmd 0 t 1:8:3132313231323132
hw_fakeIO: CMD: 1:8:3132313231323132
Response: 
>> cmd 2 p
Response: 
BUS          ID     LENGTH    MESSAGE             ASCII       DESCR    COUNT
hw_fakeIO    0x1    8         3432343234323432    42424242             1
```

Our custom module successfully detected the string `12121212` in the CAN message and replaced it with `42424242`.

We can also call our `tamper` module function to dynamically change the module configuration:
```bash
>> cmd 1 tamper 11111111 42424242
Response: New tampering configuration 11111111: 42424242
>> cmd 2 c
Response: Buffers cleaned!
>> cmd 0 t 13:8:3131313131313131
hw_fakeIO: CMD: 13:8:3131313131313131
> cmd 2 p
Response: 
BUS          ID     LENGTH    MESSAGE             ASCII       DESCR    COUNT
hw_fakeIO    0xd    8         3432343234323432    42424242             1
```