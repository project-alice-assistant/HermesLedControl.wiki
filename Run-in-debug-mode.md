Stop the service
- `sudo systemctl stop snipsledcontrol`

CD to the directory
- `cd snipsLedControl_vXXXXX`

Change logs permissions
- `sudo chown -R pi logs`

Run SLC, add need confiugurations for your hardware!!
- `python main.py --debug=True`