# General logic
The audio-to-MIDI process for drums must do 2 things as perfect as possible:
1. Detect every hit/not miss a hit
2. Not pick up tails as hits

This is a complex task and we try to achieve it using a custom algorithm and pre-processing techniques different for each stem

# The custom plugin
Reaper provides a plug-in for drums audio to MIDI recording: JS: Auydio To MIDI Drum Trigger. The problem is that it's fiddly and a bit limited and this results in either not enough hits detected or, more often, a lot of false hits from the tails. I forked the plugn-in, called it JS: Auydio To MIDI Drum Trigger Pro, and added some logic to it. The added logic is straightforward: whenever a hit is detected with the original plug-in's logic, a check is in place. We check the actual peak around where the hit was detected using a small window (10ms) to avoid catching a depression in the sound wave and compare it to a lookback period of n ms. If the ratio between the average volume of the lookback window and the peak is over a certain threshold, we consider the hit an actual hit. If not, it means we're still in the tail and/or there is no sinificant change in volume that suggests a hit happened. A wider lookback window is better with loose attacks. Based on the type of song, the multiplier threshold might work better with a lower or higher value. Do not fine tune this unless you do this song by song: small increments or decrements make little difference in general and what you do to make it work  better for a song will probably make it work worse for others. Use the default values for general purposes and tailor them for specific scenarios.

IMPORTANT! The original plug-in uses a Retrigger interval parameter that prevents the plug-in from detecting repeated hits in a short time, with the goal of ignoring false positives. First of all, this is badly handled and it ends up simply detecting a false hit but a bit later. Second, because this parameter is largely overridden by the new algorithm, a large Retrigger interval will interfere with the Pro plug-in. Keep it very small as per default.

## Snare
Snare is the simplest of the stems to detect. It has a very clean attack, the start of its wave form is almost perfectly vertical. No pre-process needed, standard lookback window

## Kicks
Bass drum has a looser attack but short tails. For now it still uses the stock JS: Auydio To MIDI Drum Trigger plugin.

## Cymbals
All cymbals require audio pre-processing to give more volume to the tracks, otherwise some hits might not make it to the threshold and lowering it too much creates false positives. So all cymbals get normalized.

## Rides
Very tight attack, short tail, not that dissimilar to snare. They use the Pro plug-in

## Hi-hats
Looser attack, this is where the Pro plug-in does wonders. With it, 1/16th notes become detectable without generating false hits or very few. 

## Crashes
Crashes are extremely tricky because:
1. They have very loose attacks
2. Their tail is long and chaotic, with the tail in some cases increasing instead of decreasing. 
Crashes undergo a processing that gets rid of softer sounds, before normalization. This creates more defined wave forms. Then for note detection crashes use wide lookback windows, 4x the windows the other instruments use. Finally, crashes use a larger Retrigger interval that helps with ignoring false positives.
