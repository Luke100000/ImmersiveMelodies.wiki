Some information about the config:

* `showOtherPlayersMelodies` Let player see what others upload.

* `parseAllMidiTracks` Client side, when true all tracks of a midi files are uploaded as separate melodies, as mixing instruments does not make sense. Otherwise, only the most active one is chosen. This is a temporary solution.

* `getBufferDelay` The buffer captures smaller lags to ensure a smooth melody. Max is 150, as 3 skipped ticks will prevent any notes from being played at all.

* `mobInstrumentFactors` A mapping between entity ids and their chance that they spawn with a random instrument.

* `forceMobsToPickUp` Forces mobs to pickup and prefer instruments, unrelated to their local difficulty.

* `maxAudibleDistance` The maximum distance sounds are updated: it is NOT the `attenuation_distance` and increasing this value without a resource pack has no effect!