## Migrate devices from a legacy Helium console

A wizard has been created to simplify the mass migration of devices from Helium Legacy to Chirpstack LNS. 
We recommend to migrate a first device to check that everything is correct. You will have to manually create your integration with your application server as currently this can't be automatically setup. Please notice that the payload format from chirpstack is different from the one helium legacy used. 
Once the end-to-end communication is working, you can migrate the rest of the fleet.

Only if your device was on a legacy console with the same OUI as the Chirpstack console (same connectivity provider) it can be live migrated. In the other situation your device will have to rejoin to communicate on the network. Well developed devices will rejoin on their own after a certain time ( can be up to 1-2 days ), other will require a reboot.

## Manually add a device into chirpstack

You can add a device into chripstack in a normal way... but ... you have a certain consideration to care about appEUI: Chripstack does not use appEUI and as a consequence it is setup to 0. Helium cares about appEUI. So if your device is setup with an appEUI set to 0, nothing special needs to be done. If your device has an appEUI already setup you will have to let Helium knows that appEUI. 

![image](https://github.com/disk91/helium-chirpstack/assets/5033427/6e717630-02ca-4ac1-b9bd-904429ceefdc)


For doing this, edit the device configuration / variable and create a variable named `app_eui` with value your appEUI hex string.

## ...
