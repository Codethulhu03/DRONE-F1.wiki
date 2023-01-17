
# Coding Conventions for the existing structure

* PascalCase for Classes
* camelCase for Members
* CAPITALIZED_SNAKE_CASE for Constants/Literals
* prefix '\_\_' for private Members
* prefix '\_' for protected Members
* double-quoted strings where possible
* single-quoted strings for single character strings
* doctype comments for method descriptions
* Used libraries are encapsulated inside a compatibility-class (compatibility package)
* Typing hints used where readily possible


# Architecture

## Structure overview

Any drone consists of multiple modules that can communicate with each other based on a event-driven architecture mediator topology. On startup, the program will check which modules are available by reading the __init__.py files - Any class not imported there won't be recognized as module.

After reading the configuration file the program will loosely check for any errors or deprecated configuration files. If any inconsistencies are found a new configuration file is generated - the old one is backed up (this will remove previous backups).

[![](https://mermaid.ink/img/pako:eNqNVk1v2zAM_SuGc0mQpD_AhwJd0wEDWixYP065MBLtCJWlQJIbZF372yfJWizZTlZfbD9S5OMTKfs9J5JiXuSEg9YrBpWCeiMye1GmkBgmRfb0rUW8T3b3hsKslSSotVTZe2tz10Q3W00U2-J0FqGNGMcVMI1TdOFieN-G_uf6Eed-QMrAnMuqdGFZE_PpKT4d97jI7pk2n53zvKPSLVtk-G9BRGQe8_6f86T2zDBiHfN-vnmJKS_38oAKaZFtpeQRDlbwNxzAFAwU2UpJgSv7GFmYYIYBZ78Taec-TkTHgxT7cNDWsVsu_1yf5I3h6-xeVhWqZBskbTh-paLJeEUT7mMWSWxvIFKUrFr5gm_9c6PAdWFa-GS88Imn8byfOsUG-EoeRN_yVakGHRHjQhpWHtPmbkRP5SCaFzqdoZ5dOuV72NgutEi8C_ODYpbyjTjG7PbjqGLCDMA-mkzfI4r-xCsE2sJuf6Zto_6Cg3ubZZ0liRbitC3nK0zPF-DNYMixRXGQrANm2RqUa4reoISsXdxB4s50dRUCxoxuZV03ghHfhz-EQVUCSdrfta2wp2XSApTpMdgoELpmJvBfA3lFMwv3RFqCdnQuuIXCztA7I68dKqMk52nnTEaPmFOC05JB0MhmtTsJOWYc55lw24HVi5-hSFprkQYKa5KjwYa2RIqs5BIiSZdbJYES0CYserDjB5Wd5VFZB2R88d17zPw7Z9XOnCGuZGPsEcjdp-jFtoNUn3FZjVLugwKqQlNkrUNk38kaXc1SUSbsBOi4l-AVf5Zl6BGnCwi66p19O8npWmrm1LrsqdA0SjzJe2gE2V325Ra77FFJI896BJEHug00zhd5jaoGRu1fild1k5sd1rjJC_tIQb1u8o34sH7N3mbDO8qsgHlRAte4yKEx8vEoyAlovcKvTkA__gK8js4t)](https://mermaid.live/edit#pako:eNqNVk1v2zAM_SuGc0mQpD_AhwJd0wEDWixYP065MBLtCJWlQJIbZF372yfJWizZTlZfbD9S5OMTKfs9J5JiXuSEg9YrBpWCeiMye1GmkBgmRfb0rUW8T3b3hsKslSSotVTZe2tz10Q3W00U2-J0FqGNGMcVMI1TdOFieN-G_uf6Eed-QMrAnMuqdGFZE_PpKT4d97jI7pk2n53zvKPSLVtk-G9BRGQe8_6f86T2zDBiHfN-vnmJKS_38oAKaZFtpeQRDlbwNxzAFAwU2UpJgSv7GFmYYIYBZ78Taec-TkTHgxT7cNDWsVsu_1yf5I3h6-xeVhWqZBskbTh-paLJeEUT7mMWSWxvIFKUrFr5gm_9c6PAdWFa-GS88Imn8byfOsUG-EoeRN_yVakGHRHjQhpWHtPmbkRP5SCaFzqdoZ5dOuV72NgutEi8C_ODYpbyjTjG7PbjqGLCDMA-mkzfI4r-xCsE2sJuf6Zto_6Cg3ubZZ0liRbitC3nK0zPF-DNYMixRXGQrANm2RqUa4reoISsXdxB4s50dRUCxoxuZV03ghHfhz-EQVUCSdrfta2wp2XSApTpMdgoELpmJvBfA3lFMwv3RFqCdnQuuIXCztA7I68dKqMk52nnTEaPmFOC05JB0MhmtTsJOWYc55lw24HVi5-hSFprkQYKa5KjwYa2RIqs5BIiSZdbJYES0CYserDjB5Wd5VFZB2R88d17zPw7Z9XOnCGuZGPsEcjdp-jFtoNUn3FZjVLugwKqQlNkrUNk38kaXc1SUSbsBOi4l-AVf5Zl6BGnCwi66p19O8npWmrm1LrsqdA0SjzJe2gE2V325Ra77FFJI896BJEHug00zhd5jaoGRu1fild1k5sd1rjJC_tIQb1u8o34sH7N3mbDO8qsgHlRAte4yKEx8vEoyAlovcKvTkA__gK8js4t)

## Event-Driven Architecture

Modules communicate internally through events. They raise (`_raise(event)`) events which get transferred by their mediator and then handled by all subscribing modules. 

[![](https://mermaid.ink/img/pako:eNqFU8tOwzAQ_BXLvbSQ9AOsqhJSeysIAcdctvYWLBqn-IEUlebbceI0cRIePiTW7uzMeGSfKS8EUkb5EYzZSHjVkGeK-CWkRm5locjTLlQaDNmABXIOlXrNhC8wD-e2ulNlQvynCu1L-K1WUlnUB-C4XjfzMd_2E5V9KU8Yk6ZECkb8WFyqhWogI8bqkQIql6OG2q_X6DgnQkMR27CN0L0Yi8y2SoHkJk2jVl_7UfehsPIgYX8cnHD24dB58Z00tmrmqr55S1Q9VM6xbiz-SLMnD91ILE3bICYhPOqCozGFHhgixu0N13KP80VcduqXhgZpcGAx1E-Bfj70HfTvUUiwI-WOX5v2InVBJiGgOJreTT-XELxOLGJs7P0_9IzkjTkcGR9Ftlx-TWPvjjXp0oT6i5mDFP6VNYfOqH3DHDPK_FaAfs9opi4e507-0uFWSE9E2QGOBhMKzhbPpeKUWe3wCmpfaou6fAMjWi0s)](https://mermaid.live/edit#pako:eNqFU8tOwzAQ_BXLvbSQ9AOsqhJSeysIAcdctvYWLBqn-IEUlebbceI0cRIePiTW7uzMeGSfKS8EUkb5EYzZSHjVkGeK-CWkRm5locjTLlQaDNmABXIOlXrNhC8wD-e2ulNlQvynCu1L-K1WUlnUB-C4XjfzMd_2E5V9KU8Yk6ZECkb8WFyqhWogI8bqkQIql6OG2q_X6DgnQkMR27CN0L0Yi8y2SoHkJk2jVl_7UfehsPIgYX8cnHD24dB58Z00tmrmqr55S1Q9VM6xbiz-SLMnD91ILE3bICYhPOqCozGFHhgixu0N13KP80VcduqXhgZpcGAx1E-Bfj70HfTvUUiwI-WOX5v2InVBJiGgOJreTT-XELxOLGJs7P0_9IzkjTkcGR9Ftlx-TWPvjjXp0oT6i5mDFP6VNYfOqH3DHDPK_FaAfs9opi4e507-0uFWSE9E2QGOBhMKzhbPpeKUWe3wCmpfaou6fAMjWi0s)

### Decorators
Python decorators are used to register a method as event processing methods. Decorators will be inherited by subclasses.

Currently, three decorators are usable for most methods:
| Decorator | Arguments | Description |
| --------- | --------- | ----------- |
| `@process` | EventType to process | Method gets called on this event |
| `@processAny`| EventType list to process | Method gets called on any of these events |
| `@evaluate` | EventType to send | Method returning value will be sent as event of given type |

Processing methods must have exactly two arguments: `self, data`, evaluating methods must return a data object (type specified in [EventType](https://github.com/Codethulhu03/DRONE-F1/blob/stripped/utils/events/EventType.py)). Processing decorators will be inherited, so the decorator can be omitted from subclasses.


## Module structure
* A module can be described as an asynchronously threaded event processor that implements one separate function of the drone system. 
* Modules run in a two phase loop separated by the `powered` and `active` states. 
* If a module is `powered` it can be started and stopped at will - which de-/activates the processing loop. 
* The thread will die when a module powers down. 
* While in its active state, a module will act as a basic event processor, working through the event queue and calling the overridable `_run` method once per pass.
* A usable module needs to be imported in their respective packages init.py file for the software to recognize it - apending it to the configuration file
* Any module can define a dictionary `ARGS: dict[str, Any]` containing configuration arguments and their default values. Those arguments can then be configured in the YAML configuration file

#### Method Overview:
| Signature | Description | Notes |
| --- | --- | --- |
| `__init__` | Python intialization | receives mediator for event processing, logger for outputs, configData for user configuration |
| `_initialize` | Instance specific initialization (extends \_\_init\_\_) | runs on `INITIALIZATION`-Event |
| `_powerUp` | Code run before first loop | runs on `POWER_UP`-Event |
| `_powerDown` | Code run after last loop | runs on `POWER_DOWN`-Event |
| `activate` | Activate the module | called manually, must set `self._active = True` |
| `deactivate` | Deactivate the module | called manually, must set `self._active = False` |
| `_preProcess` | Called once per loop pass before `_process` | Implement module logic here |
| `_process` | Called once per loop pass | Handle EventQueue - Shouldn't be overridden |
| `_postProcess` | Called once per loop pass after `_process` | Implement module logic here |
| `_asyncProcess` | Runs in seperate loop, every `_interval` seconds (see config) | Implement module logic here |

* It might be wise to call these base methods in their overriden functions.
* Overriding any other method is to be considered carefully.

## Module specializations
There are specific module types that handle a specialized task. Below is an overview of the existing specializations.

### Controller
Controllers are modules that should be used to change data/procedure of the UAV.

They contain a copy of the current DroneData in their variable `_data`.

#### _Channel Controller_
Channel controllers are specific communicative controllers that control the information flow of a (virtual) communication channel.

They contain a CommunicationChannel `_channel` to control and an interval `_interval` in which to send the channels data package.  

#### _Flight Controller_
Flight controllers are used to control the UAVs flight-behaviour. 

They implement following methods:
* `_takeOff(self, data: CommandData)`
* `_holdPosition(self, data: CommandData)`
* `_returnToLaunch(self, data: CommandData)`
* `_land(self, data: CommandData)`
* `_goto(self, data: CommandData)`

And contain a copy of the route `_route` as a list of Vectors, the current Target `_currentTarget` as a Vector and their home location `_home` as Coordinates.

### Communication Interface
Communication Interfaces handle transmitting and receiving of (network)packets over one networking protocol.

### Sensor
Sensors read RawData from a source and transform it into SensorData.

### Evaluator
Evaluators read SensorData and output PartialDroneData which can update the respective elements of the DroneData.

# Configuration
The main.py can be given a YAML configuration file to use, if it is not specified it will fallback to the default config.yml - If the program encounters any kind of error while loading the config, it will revert the file back to default values and save the original in [config-name].backup.yml

## config.yml
The config is a YAML file, containing all available modules in `AVAILABLE` and their respective arguments in `configuration: [module-name]`. Modules that should be active at runtime need to be selected in the `modules`-section. Drone-specific arguments like `descriptor`, `home`(Coordinates), `id` are found in the `drone`-section. The `mission`-value is currently unused. 