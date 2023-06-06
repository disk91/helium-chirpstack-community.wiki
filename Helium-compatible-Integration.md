## HTTP Integration
 
It's possible to create an helium compatible HTTP integration, this is to maintain the existing application server format and facilitate the migration. This integration also contains the Gateway location when you need this information.

In case of new project, we recommend to prefer a native Chirpstack integration.

### Migration

The HTTP integration can be imported during the migration process automatically. Just follow the migration process.
Compared to Helium Legacy console, chirpstack does not support multiple integration and you will need to manage things differently. We have no support for such situation.

### Manual configuration

If you need to configure a Helium retro-compatible integration, you need to create an integration with the following parameters:
* endpoint of the https integration _http://helium-lbforwarder-1/capture/_
* headers:
  * 

The _hendpoint_ will be called with every uplinks with a Helium payload enriched with hotspot location.

The downlink url is given in every message, the path change for every uplink and the link is only valid for 1 minute after reception of the uplink. If you need asynchronous downlink, you need to use the Chirpstack API.

### External transformation

You can also choose to receive the Chirpstack payload on your server and request a payload transformation and enrichement by calling the transformation service.

