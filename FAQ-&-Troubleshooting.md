# Limitations

## IPTV stream doesn't work if 2 or more devices watches the same stream at the same time.

This is re-streaming protection implemented by your IPTV provider.

In order to fix it, I would need to implement a caching/re-streaming mechanism (1x ingoing stream, multiple outgoing streams), but (at the moment) I have no plans to do it due to complexity of it.

## Content not loading from different (source) ip/network.

This is re-streaming protection implemented by your IPTV provider.

The following workarounds could be used:
* Setup VPN server on the same host where Stalkerhek is hosted, then connect your TV box (or configure router in such way) to that VPN server
* Setup HTTP proxy server on the same host where Stalkerhek is hosted, then redirect all the traffic of TV box (or configure router in such way) to that server.
* Use below mentioned `rewrite` option.

As an alternative to VPN or HTTP proxy, a `rewrite` configuration option has been introduced to address this issue and redirect IPTV streams traffic to Stalkerhek HLS service, which works fine with apps like [OTT Navigator IPTV](https://play.google.com/store/apps/details?id=studio.scillarium.ottnavigator) but completely breaks functionality of actual STB boxes that load Stalker portal in "website" mode. Here is the status of the `rewrite` configuration option:
* **IPTV streams** will be redirected to HLS service, **works**.
* **TV archive** won't be redirected, does **not work**.
* **VOD** won't be redirected, does **not work**.