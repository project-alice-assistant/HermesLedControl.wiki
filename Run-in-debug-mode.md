Stop the service
- `sudo systemctl stop hermesledcontrol`

CD to the directory
- `cd hermesLedControl_vXXXXX`

Run HLC, add needed configurations for your hardware with the required arguments: [https://github.com/project-alice-assistant/HermesLedControl/wiki/Arguments-customization](https://github.com/project-alice-assistant/HermesLedControl/wiki/Arguments-customization)

A typical argumented command would be 
- ` ./venv/bin/python3 main.py --debug=True --engine=projectalice --hardware=respeaker2 --pattern=projectalice`