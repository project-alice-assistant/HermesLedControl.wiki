Stop the service
- `sudo systemctl stop snipsledcontrol`

CD to the directory
- `cd snipsLedControl_vXXXXX`

Change logs permissions
- `sudo chown -R pi logs`

Run SLC, add need confiugurations for your hardware!!
- `./venv/bin/python3.5 main.py --debug=True`