# qAuth wiki

## Endpoint : JSON Packet
***
### Register
Registers a new user  

    /register: {"email":"",
                "password":"",
                "deviceId":"",
                "gcmid":""}  
Registers a new device  

    /register/device: {"email":"", "password":"", "deviceId":""}  
Registers a new trusted bluetooth device  

    /register/bluetooth: {"email":"",
                          "password":"",
                          "bluetoothId":"",
                          "publicKey_n":"09",
                          "publicKey_e":09}

### Provider
Registers a provider (This point is for debugging only)  

    /provider:  {"provider":"", "key":"", "package":"", "callback":""}

Returns a list of available providers  

    /provider/available: {"packages":["",...,""]}
Connects a user with a provider to provide 2FA  

    /provider/activate:
Disconnects 2FA  

    /provider/deactivate:  

