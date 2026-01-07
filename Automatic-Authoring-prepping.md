# Tracks preparation for drums
You can one-click prep your Reaper project for automatic authoring. Since automatic mapping of audio to MIDI notes for now is only available for drums, we'll go over only prep_automation_drums_tracks.lua, which specifically handles drums sets.

## Getting your audio
### Feeding it
The first step is to get isolated drums stems, meaning not just isolated drums but snare, kick, ride, etc. tracks. Start feeding your song audio to a stems separation processor. Mypick is [mvsep](https://mvsep.com), that also has a very reasonable premium credits plan. Use whatever model you think is best, I'm using the latest Ensemble model. The objective is to get all stems extracted: kick, snare, hi hat, ride, crash and toms (you will also end up with a residuals track possibly). You should also have the complete drums track (not mandatory but recommended for quickly inspecting the complete drums audio) and the complete song for reference.
### Prepping it
Your resulting stems will (and should) contain the name of the stem in the file name. If you want to take full advantage of the automated prepping process, make sure your file names contain these strings:
snare
kick
toms
crash
ride
hh
drums
residual or other or others
preceded by a dash (-) or underscore (_) or wrapped in them. Make sure the file names match this pattern perfectly so you won't need to do anything manually.

Note: residuals are not required but they will be moved to the proper track if provided, even if they are not used for authoring

## Importing your audio
### Get the files and the application
Pull and open the Automatic Mapping Reaper template: it's compatible with recent Reaper versions, I've tested it with Reaper 7. If you use an old Reaper version, like 4.22, you can still use Reaper in portable mode and run v.7 just for the automated transcription, and then switch to a previous version to author. However you choose to proceed, your Reaper version must be able to work with Lua and must support the plug-ins needed for mapping.

### Import your files
The Automatic Mapping template uses FX and names that are required for the prepping script to work: do not disable or rename anything, do not mute/unmute in this stage of the process. Simply drag your stems on to the project at the bottom of the tracks stack.

## Running the script
### Load the script
Pull prep_automation_drums_tracks.lua, then in Reaper: Actions > Show actions list > New action > Load ReaScript. You only need to do this once, after that the script will always be available. You can also bind it to a keys combination.

### Run the script
The script will proceed to do a number of actions:
- Move all the imported media items into the prepared tracks
- Normalize ride and hi hat into a new track, only used for note detection
- Clean up and normalize the crash into a new track, only used for note detection
- Get rid of empty tracks left over by the media items that were moved
The script will ask 2 times confirmation to delete a track: confirm.

You can now line up your audio tracks and create the tempo map or you can import your existing tempo map and properly align the audio.