## Description
Play background music
## Syntax
```c#
public static int PlayMusic(AudioClip clip, float volume, bool loop, bool persist, float fadeInSeconds, float fadeOutSeconds, float currentMusicfadeOutSeconds, Transform sourceTransform)
```
### Parameters
| Name| Type| Description
| --- |---| ---
| `clip`| AudioClip| The audio clip to play|
| `volume`| float| The volume the music will have|
| `loop`| bool| Wether the music is looped|
| `persist`| bool| Whether the audio persists in between scene changes|
| `fadeInSeconds`| float| How many seconds it needs for the audio to fade in/ reach target volume (if higher than current)|
| `fadeOutSeconds`| float| How many seconds it needs for the audio to fade out/ reach target volume (if lower than current)|
| `currentMusicfadeOutSeconds`| float| How many seconds it needs for all music audio to fade out. It will override  their own fade out seconds. If -1 is passed, all music will keep their own fade out seconds|
| `sourceTransform`| Transform| The transform that is the source of the music (will become 3D audio). If 3D audio is not wanted, use null|

### Return Value
| Type| Description
| ---| ---
| int| The ID of the created Audio object|