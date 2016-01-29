## farcap-geocoder wiki

### Goals

The goal of `farcap` is to have a modern JavaScript module for geocoding. The name "farcap" is an acronym.
- "far" is for "forward and reverse" because the module maps locations-to-addresses and also maps addresses-to-locations.
- "cap" is for "caching and Promise-based" because is has a Promises-based interface, which makes for implementing caching easy.

The module should be able to work with Leaflet but is not a Leaflet control. There is (to be) a Leaflet control which works with
`farcap` but that is an additional layer beyond the core functionality. `farcap` does not assume it is loaded in a browser, working with Leaflet, although it can.

There should be an (internal) interface to (reverse) geocoding services, much like the MIT-licesed Leaflet control known as [L.GeoSearch](https://github.com/smeijer/L.GeoSearch/tree/master/src/js). Indeed that may actually be the interface chosen, although there are [other liberally licensed candidates that have interfaces](https://github.com/perliedman/leaflet-control-geocoder). 
