# Digital Twin Manager Usage Guide
This guide explains how to use and setup experiments in the [DigitalTwinManager by ICS](https://github.com/LarsLeferenz/DigitalTwinManager).

## Configuring the manager
After installing the manager, it should look something like this:

![GUI](imgs/GUI.png)

### Using simulated drones
To run [DRONE](https://github.com/Codethulhu03/DRONE) through the manager, you'll need to create a config and optionally a mission (Mission are not yet supported as the *DRONE* feature is still in development [Oktober 22]).

To create a config go to __Setup > Manage DRONE Configs__ 

![SetupConfig](imgs/SetupConfig.png)

Give your new config a name, select a DRONEs main.py file and select a config.yml file to run with DRONE.

The python interpreter could be __python__ or __python3__ on linux. Optionally you could also give the path to a virtual environment. In a nutshell, whatever you would put into your terminal to run DRONE, e.g. `<interpreter> main.py`.  
The interpreter should have all the nessacary pip packages to run *DRONE*.

To create a mission go to __Setup > Manage DRONE Missions__ 

![SetupMission](imgs/SetupMission.png)

Give your new mission a name and select a mission.yml.

Now you can spin up a *DRONE* instance through the manager, just click on __Add Simulated Drone__ in the drone list.

![Create Simulated](imgs/Create%20Simulated%20Drone.png)

Give it a name, select a config, optionally a mission and then press __Add Drone__

The drone should now appear in the drone list. To access the *DRONE* CLI, press __Change to DRONE CLI__ in the terminal.

### Using remote drones

You can setup virtual sensors for remote drone under __Setup > Manage Virtual Sensors__ 

![Manage Virutal Sensors](imgs/ManageVirtualSensors.png)

Virtual sensors are still in development.

To connect to a remote drone running a valid *DRONE* instance, press __Connect to Remote Drone__

![Connect Remote Drone](imgs/ConnectRemoteDrone.png)

The update rate is the rate at which positional updates will be recieved from the remote drone.
The positional accuracy is the minimal distance between the digital twin and the remote drone before the digital twin will move to the real position. 

Now press __Test Connection__.

If the test succeeds, you can add the drone.


### Setup an AirSim environment

Go to __Setup > Manage AirSimEnvironments__

![Create Environment](imgs/CreateEnvironment.png)

Give your environment a name and select a binary. Now finding the window name is critical, start your binary externally and look in your taskbar at the title of the airsim window. On windows it will need to match 1:1, e.g. *Blocks Environment for AirSim Blocks Environment for AirSim* including a trailing space. The __.\findWindowTitle.bat__ script from the GitHub repository will list all open window titles, including trailing spaces. On linux a regex match will suffice e.g. *Blocks*.

## Starting an experiment

After you have added your drone you can press __Start AirSim__ with the environment selected in the drop down.

You should now see an AirSim window embedded in the manager

![Finished](imgs/Finished.png)

Congratulations. You are ready to run your experiment.

To sync your remote drones position and activate the virtual sensors, press the __Sync__ button in the list entry.

To add more drones you'll need to stop AirSim, add the drones and then restart it.