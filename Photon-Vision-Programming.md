# Photon Vision
Photon Vision uses our Orange Pi to process visual information to drive the robot to specific positions. We connect to a webserver to change or configure the connected cameras. You can find the PhotonVision docs [here](https://docs.photonvision.org/en/latest/).
### Webserver Address
Connect to this web address to see the webserver:  
10.8.47.11:5800
### Console Login Info
This information is for logging in directly into the Orange Pi PhotonLib:
```bash
login: pi
password: raspberry
```

### All connection to set up the Orange Pi:  

Driver station (DS) port on field radio -> Laptop (ethernet)

AUX 1 -> Orange Pi (ethernet)

RIO -> Power (POE)

USB C power -> Orange Pi

### LED Light Status

Red LED = Board has power.

Other LED = Kernel is starting/running.

If the other LED isn't on but the red LED is, the orange pi may not have enough power to start the kernel.

> TODO: DOCUMENT THE ACTUAL FRC CODE