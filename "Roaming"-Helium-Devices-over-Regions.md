## "Roaming" Helium Devices over regions

Helium is a global network, it support devices deployed on any regions. Chirpstack is a Region based LNS: it support mulitple region but a device is attached to a given region (US915, EU868...) so Chirpstack has some limitation in regard of what you can do with Helium.

### Exemple of situation

- You are selling devices & services over distribution channels, devices are pre-setup with credentials, you don't know when they are switched on in what region they will. End user select it but you don't.

- You have device that can move from a region to another (mapper, tracker applications) they can be in a given region (Let say EU868) and then move to another (let say US915).

With chirpstack natively, you can't really address these situations as the device is declared in a single region.

### What the project do to fix this

- By detecting a device is trying to join from a different region than the one currently setup, it will search for a device_profile using the same name but in the right region and dynamically update the device_profile used by that device.

### Consequence

- A device can automatically set the right region dynamically
- A device need to rejoin to switch region dynamically
- The first Join in the new Region is lost and a second join is required

### Set it up

The only thing that needs to be configure to enable this feature is to create different device profile with similar name in the tenant for each of the region you want to support.

<img width="1033" alt="image" src="https://github.com/disk91/helium-chirpstack-community/assets/5033427/502417f9-887c-4f1c-9331-c1f5fea92489">

The device_profile name contains the region and the name, make sure you maintain this name structure in your setup.

### Testing

When you test roaming feature, you need to take certain points into account:
- you need to have at least 1 minutes in between JOIN or your JOIN will be ignored for roaming
- The first Join received will be rejected by LNS but it will switch the configuration, the next one will be accepted on the right region
- In Chirpstack, the Device Profile (region) will not be updated in the *UI* until you exit the device page and re-enter into it (changing the tab is not sufficient)



 