## Description
Sets the audio volume
## Syntax
```c#
public void SetVolume(float volume, float fadeSeconds, float startVolume)
```
### Parameters
| Name| Type| Description
| --- |---| ---
| `volume`| float| The target volume|
| `fadeSeconds`| float| How many seconds it needs for the audio to fade in/out to reach target volume. If passed, it will override the Audio's fade in/out seconds, but only for this transition|
| `startVolume`| float| Immediately set the volume to this value before beginning the fade. If not passed, the Audio will start fading from the current volume towards the target volume|