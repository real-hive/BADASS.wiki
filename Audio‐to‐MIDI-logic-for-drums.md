# General logic
The audio-to-MIDI process for drums must do 2 things as perfect as possible:
1. Detect every hit/not miss a hit
2. Not pick up tails as hits

This is a complex task and we try to achieve it using a custom algorithm and pre-processing techniques different for each stem

# The custom plugin
Reaper provides a plug-in for drums audio to MIDI recording: JS: Auydio To MIDI Drum Trigger. The problem is that it's fiddly and a bit limited and this results in either not enough hits detected or, more often, a lot of false hits from the tails. I forked the plugn-in, called it JS: Auydio To MIDI Drum Trigger Pro, and added some logic to it. The added logic is straightforward: whenever a hit is detected

## Snare
Snare is the simplest of the stems to detect. It has a very clean attack, the start of its wave form is almost perfectly vertical