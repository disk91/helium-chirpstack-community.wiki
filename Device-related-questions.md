### My device does not join and the Event logs indicates `Code: OTEE` `Level: ERROR`, when clicking on the log details it indicates `DevNonce has already been used`

**Reason** - The device is trying to connect but failed in doing it, (or your device is under attack by a replay - rare), it has done so many retry that the devnonce are reused (they are taken randomly with 65536 differents values). 

**Why** - Many possible reasons for this, noise around the device, device battery level, too weak signal ... But for sure the device does not respect the Join Duty Cycle as specified in the LoRaWan norm.

**Solution** - There is no software solution solve the physical solution but you can give more chance to the device to connect by reseting the DevNonce list. This can be done through the API. The easiest way to do it is the following:

1 - create an API key
2 - Go to top right menu, select `API Documentation`
3 - Click on `Authorize` and enter `Bearer ` + your API Key and connect
4 - Go to endpoint [DELETE /api/devices/{devEui}/dev-nonces](https://console.heyiot.xyz/rest-api/#/DeviceService/DeviceService_FlushDevNonces) 
5 - Click on `Try it out`
6 - Enter the device EUI in the input box
7 - Execute
