## HTTP Integration
 
It's possible to create an helium compatible HTTP integration, this is to maintain the existing application server format and facilitate the migration. This integration also contains the Gateway location when you need this information.

In case of new project, we recommend to prefer a native Chirpstack integration.

### Migration

The HTTP integration can be imported during the migration process automatically. Just follow the migration process.
Compared to Helium Legacy console, chirpstack does not support multiple integration and you will need to manage things differently. We have no support for such situation.

### Manual configuration

If you need to configure a Helium retro-compatible integration, you need to create an integration with the following parameters:
* endpoint of the https integration _http://fwdlb:8082/capture/_
* headers:
  * __htype__: type of integration, can be _http_ 
  * __hendpoint__: url to call on every upink received
  * __hverb__: type of call, can be _post_ or _put_
  * __hheaders__: is a list of headers you want to pass like _{ "Authorization": "Bearer  jhfkhsldk", "Key" : "12356" }_ or _{}_
  * __hurlparam__: is a list of params to be added to the url after the __hendpoint__ like _hheader_ in term of format
  * __hid__: is a reference to helium legacy console, no need to be filled 

  * __huptopic__: not yet supported
  * __hdntopic__: not yet supported

The _hendpoint_ will be called with every uplinks with a Helium payload enriched with hotspot location.

The downlink url is given in every message, the path change for every uplink and the link is only valid for 1 minute after reception of the uplink. If you need asynchronous downlink, you need to use the Chirpstack API.

### Add the app_eui into the Helium payload

As Chirpstack does not use app_eui, you need to manually add it into the chirpstack structure to be processed by the forwarder. As the integration is at a group of devices, you need to add this information in the decoding object created by the **Codec** in the **Device_profile**.

As an exemple you can add it that way:
```
function decodeUplink(input) {
  return {
    data: {
      ...,
      appeui: input.variables.app_eui
    }
  };
}
```

### External transformation

You can also choose to receive the Chirpstack payload on your server and request a payload transformation and enrichement by calling the transformation service.

