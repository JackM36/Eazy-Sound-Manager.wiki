## Description
Play a sound fx
## Syntax
```c#
public static int PlaySound(AudioClip clip, float volume, bool loop, Transform sourceTransform)
```
### Parameters
| Name| Type| Description
| --- |---| ---
| `clip`| AudioClip| The audio clip to play|
| `volume`| float| The volume the music will have|
| `loop`| bool| Wether the sound is looped|
| `sourceTransform`| Transform| The transform that is the source of the sound(will become 3D audio). If 3D audio is not wanted, use null|

### Return Value
| Type| Description
| ---| ---
| int| The ID of the created Audio object|