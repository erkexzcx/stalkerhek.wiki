# HLS service

This service spawns a HTTP web server that returns HLS playlist of all Stalker IPTV channels. All returned IPTV links are rewritten in a way that all the stream traffic will go through this application, eventually hiding original viewer's source IP from IPTV provider as well as hiding IPTV provider's server IP/host from IPTV viewer.

There is no caching - if 5 devices are watching the same channel, the IPTV provider will receive 5x more requests.

This service is needed if you enable `rewrite` option in configuration file for Proxy service.

# Proxy service

