## Description
Stop all audio playing
## Syntax
```c#
public static void StopAll(float fadeOutSeconds)
```
###Parameters
| Name| Type| Description
| --- |---| ---
| `fadeOutSeconds`| float| How many seconds it needs for all audio to fade out. It will override  their own fade out seconds. If -1 is passed, all music will keep their own fade out seconds|