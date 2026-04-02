# WAMP Server written in Python for the Labgrid project

Backend router between a frontend and the labgrid coordinator. The router is implemented using the WAMP protocol and provides an interface for the frontend to interact with the labgrid coordinator. This repository contains the code for the backend router of a group project for a university course with the frontend implemented in a separate repository. The backend communicates with the frontend via WAMP and simple RPC calls and with the labgrid coordinator via its REST API.

## Usage

To start the python backend router run following command in this directory.

```sh
> python -m labby [-h] [--backend_url URL] [--backend_realm REALM] [--frontend_url URL] [--frontend_realm REALM] [--prompty] --exporter EXPORTER
```
__NOTICE__: 
 Supplying a exporter is mandatory and can either be set via commandline args with the `--exporter` option or in a `.labby_config.json` file in the current working directory with a `"exporter" : "exporter"` key.

The port of the crossbar router is `8083` and can be changed in the [config](./labby/router/.crossbar/config.json).

To establish a connection to the labgrid coordinator it might be required to use ssh-port-forwarding (`ssh -L`).

The currently implemented RPC endpoints can be found in the [API-Definition](./doc/wamp_api.md). The returned resources and places are identical to those defined in the [labgrid-doc](https://labgrid.readthedocs.io/en/latest/configuration.html#resources).

We advice the use of a virtual python environment, like conda, virtualenv or pipenv to handle the Python Interpreter and requirements.

## Requirements

* Python >= 3.7
  * Modules: Autobahn, Crossbar

### Windows

* Additionally Crossbar requires [Pywin32](https://crossbar.io/docs/Installation-on-Windows/#installing-the-dependencies) on Windows


### Refrences

* [labgrid](https://labgrid.readthedocs.io/en/latest/)
* [Crossbar](https://github.com/crossbario/crossbar)
* [Autobahn](https://autobahn.readthedocs.io)