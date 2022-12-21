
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

## Decorators
Python decorators are used to register a method as event processing methods. Decorators will be inherited by subclasses.

Currently, four decorators are usable for most methods:
| Decorator | Arguments | Description |
| --------- | --------- | ----------- |
| `@process` | EventType to process | Method gets called on this event |
| `@processAny`| EventType list to process | Method gets called on any of these events |
| `@evaluate` | EventType to send | Method returning value will be sent as event of given type |

Processing methods must have exactly two arguments: `self, data`, evaluating methods must return a data object (type specified in [EventType](https://github.com/Codethulhu03/DRONE-F1/blob/stripped/utils/events/EventType.py)). 
