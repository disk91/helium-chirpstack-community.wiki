Previously in the helium legacy console, there was a Hotspot page where it was possible to see the status and location of gateways processing you device data.

This feature dos not exist in Chirpstack, there is a Gateway menu but it can't be used for Helium network and the accounts are not authorized to add entries into this page.

If you have a dedicated instance and you are admin, you can add Helium Hotspots into this page based on the hotspots devEUI (you see them in the gateway-bridge logs).

The reason why we can't see the gateways is that from this view you can access the whole data traffic associated to that gateway.

If you need to manage information about your gateways / hotspots, you need to make this on your application backend.