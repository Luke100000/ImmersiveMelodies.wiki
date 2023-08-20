Some information about the config:

* `showOtherPlayersMelodies` Let player see what others upload.

* `parseAllMidiTracks` Client side, when true all tracks of a midi files are uploaded as separate melodies, as mixing instruments does not make sense. Otherwise, only the most active one is chosen. This is a temporary solution.

* `getBufferDelay` The buffer captures smaller lags to ensure a smooth melody. Max is 150, as 3 skipped ticks will prevent any notes from being played at all.

* `mobInstrumentFactors` A mapping between entity ids and their chance that they spawn with a random instrument.

* `forceMobsToPickUp` Forces mobs to pickup and prefer instruments, unrelated to their local difficulty.