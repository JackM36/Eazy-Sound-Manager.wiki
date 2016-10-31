## Setup
No setup is needed. Just place the SoundManager.cs script somewhere inside your assets folder, and you are ready to go.

DO NOT ATTACH THE SCRIPT ON ANY GAMEOBJECT

## Play Music & Sounds
To play a new audio, just use [PlayMusic](https://github.com/JackM36/Eazy-Sound-Manager/wiki/SoundManager.PlayMusic-Method) for background music, [PlaySound](https://github.com/JackM36/Eazy-Sound-Manager/wiki/SoundManager.PlaySound-Method) for sound fx, and [PlayUISound](https://github.com/JackM36/Eazy-Sound-Manager/wiki/SoundManager.PlayUISound-Method) for UI sound fx. These functions return a unique audioID, which can be later used to access the created Audio. Note that playing a new music audio, will stop the previous one. However, multiple sounds can be played at the same time.
###Example
```c#
int backgroundMusicID = SoundManager.PlayMusic(musicAudioClip, 0.7f, true, false, 1, 1, -1);
```

## Accessing Audios
As stated above, each Audio has its own audioID. This ID is used to access them later if needed. You can play, stop or pause Audios individually.
###Example
```c#
Audio backgroundMusicAudio = SoundManager.GetAudio(backgroundMusicID);
backgroundMusicAudio.Stop();
```
Another way to access Audio objects, is to search using the AudioClip.
###Example
```c#
public AudioClip backgroundMusicClip;
...
Audio backgroundMusicAudio = SoundManager.GetAudio(backgroundMusicClip);
backgroundMusicAudio.Stop();
```
Moreover, several settings like the fade in/ fade out speed, audio volume or whether to keep looping can be changed by accessing an Audio object.
###Example
```c#
backgroundMusicAudio.SetVolume(0.5f);
backgroundMusicAudio.loop = false;
```

## Global Volumes
The are four types of global volumes. The global volume, the music global volume, the sound FX global volume and the UI sound FX global volume. The global volume affect all of them. The music global volume affects only music audios, the sound FX global volume affects only the soundFX audios and so on.
###Example
```c#
SoundManager.globalMusicVolume = 0.3f;
```


For more information on the API methods and properties, please read the [API Documentation](https://github.com/JackM36/Eazy-Sound-Manager/wiki)