It is not possible to add a Gateway via the console. This restriction exists because ChipStack includes an option to add Gateways, but ChipStack is not natively designed to work with the Helium network. In Helium, Gateways are part of the network itself, while the console is just a single LNS instance connected to the network among others. Therefore, Gateways should not be linked to a specific console, but to the Helium network as a whole.

A Gateway must be registered with the Helium network and will then be automatically accessible by any LNS/console instance connected to the network. Additionally, improperly formatted direct messages from Gateways can interfere with service operations, which is another reason why Gateway addition is blocked on the console.

To add a Gateway to the Helium network, you must either:

- Use a Helium-compatible hotspot, which will automatically be registered upon setup,
- Or use a standard LoRaWAN Gateway, which must be linked to a Gateway-RS module deployable on a third-party server.

A service (helium node) is available to connect standard LoRaWan Gateways to the Helium network — you can contact us through the website [heyiot.xyz](https://www.heyiot.xyz/offers/) to access this service.