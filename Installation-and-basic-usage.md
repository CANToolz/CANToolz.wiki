# Installing CANToolz from GitHub

CANToolz can easily be installed using the `setup.py` script in the root directory of the repository. The installation can be completed with the following commands:
```bash
$ git clone https://github.com/CANToolz/CANToolz.git
$ cd CANToolz
$ python setup.py install
```

The installation script creates a `cantoolz` command alias that can be used to start CANToolz from anywhere in your terminal:
```bash
$ cantoolz -h
usage: cantoolz [options]

optional arguments:
  -h, --help            show this help message and exit
  --config CONFIG, -c CONFIG
                        Load config from file
  --gui GUI, -g GUI     GUI mode, c - console or w - web
  --host HOST           Host for the web interface
  --port PORT, -p PORT  Port for web interface
```

# Configuration

It is possible to start CANToolz with a specific configuration by using the `--config` (or `-c`) option. This CLI option expects a path to the configuration file that needs to be used by CANToolz. For instance:
```bash
$ ls
can_tamper.py
$ cantoolz --config can_tamper.y
```

# Web UI

When no `--gui` (or `-g`) option is not specified, such as in our example below, CANToolz starts its web interface by default.

```bash
$ cantoolz --config can_tamper.y


   _____          _   _ _______          _
  / ____|   /\   | \ | |__   __|        | |
 | |       /  \  |  \| |  | | ___   ___ | |____
 | |      / /\ \ | . ` |  | |/ _ \ / _ \| |_  /
 | |____ / ____ \| |\  |  | | (_) | (_) | |/ /
  \_____/_/    \_\_| \_|  |_|\___/ \___/|_/___|



CANtoolz WEB started and bound to: http://localhost:4444
	To exit CTRL-C...
```

It is then possible to access the interface by opening `http://localhost:4444` in a web browser:

![CANToolz Web Interface](http://i.imgur.com/oEbds0c.png)

# CLI

It is possible to use CANToolz's command line interface (CLI) instead of its web UI with the `--gui` option:
```bash
$ cantoolz --gui cli --config examples/a/can_tamper.py


   _____          _   _ _______          _
  / ____|   /\   | \ | |__   __|        | |
 | |       /  \  |  \| |  | | ___   ___ | |____
 | |      / /\ \ | . ` |  | |/ _ \ / _ \| |_  /
 | |____ / ____ \| |\  |  | | (_) | (_) | |/ /
  \_____/_/    \_\_| \_|  |_|\___/ \___/|_/___|



CANToolz prompt.   Type help or ? to list commands.

>> 
```