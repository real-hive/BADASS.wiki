# General logic
The audio-to-MIDI process for drums must do 2 things as perfect as possible:
1. Detect every hit/not miss a hit
2. Not pick up tails as hits

This is a complex task and we try to achieve it using a custom algorithm and pre-processing techniques different for each stem

# The custom plugin
Reaper provides a plug-in for drums audio to MIDI recording: JS: Auydio To MIDI Drum Trigger. The problem is that it's fiddly and a bit limited and this results in either not enough hits detected or, more often, a lot of false hits from the tails. I forked the plugn-in, called it JS: Auydio To MIDI Drum Trigger Pro, and added some logic to it. The added logic is straightforward: whenever a hit is detected with the original plug-in's logic, a check is in place. We check the actual peak around where the hit was detected using a small window (10ms) to avoid catching a depression in the sound wave and compare it to a lookback period of n ms. If the ratio between the average volume of the lookback window and the peak is over a certain threshold, we consider the hit an actual hit. If not, it means we're still in the tail and/or there is no sinificant change in volume that suggests a hit happened. A wider lookback window is better with loose attacks. Based on the type of song, the multiplier threshold might work better with a lower or higher value. Do not fine tune this unless you do this song by song: small increments or decrements make little difference in general and what you do to make it work  better for a song will probably make it work worse for others. Use the default values for general purposes and tailor them for specific scenarios.

## Snare
Snare is the simplest of the stems to detect. It has a very clean attack, the start of its wave form is almost perfectly vertical. No pre-process needed, standard lookback window