## OBS is not picking up the game's audio. What should I do?

Recent releases of OBS seem to struggle with recording sound data from the MRC plugin, even if it shows up in the audio mixer. If you'd prefer not to use an older version of OBS Studio, follow this guide for a workaround.

## Mirroring the audio

In OBS Studio, open the settings menu and click on the Audio tab. Click on the 'Monitoring Device' checkbox and set it to your preferred audio device.

**Note:** This setting will output OBS's captured audio to the selected device. If possible, set this to an audio device that you're not currently using.

![obs_audiosettings](https://user-images.githubusercontent.com/39755457/124381257-a5c2f080-dd15-11eb-8a1e-2bcccb9fd77d.png)

Once you've applied those settings, return to the main window. In the audio mixer, right click on 'Oculus MRC' and select 'Advanced Audio Properties'.

![obs_advancedaudio](https://user-images.githubusercontent.com/39755457/124381535-3221e300-dd17-11eb-8563-a89eee869f28.png)

Change the Audio Monitoring setting to 'Monitor Only'. This will redirect the sound data to the audio device you selected earlier.

![obs_mrcaudio](https://user-images.githubusercontent.com/39755457/124381390-63e67a00-dd16-11eb-9e50-189b2e10ae40.png)

## Re-capturing the audio
So you've mirrored the game's audio to another device. Now we'll need to capture it. Again.

Create a new source via the + icon and select 'Audio Output Capture'.

![obs_outputsource](https://user-images.githubusercontent.com/39755457/124381648-ab213a80-dd17-11eb-894a-fbe562c161d3.png)

Select an audio device via the dropdown box. **Remember to select the one you mirrored earlier!**

![obs_capturedevice](https://user-images.githubusercontent.com/39755457/124381695-ff2c1f00-dd17-11eb-95d9-330521bbfe0c.png)

That's about it. As I'm sure you can tell, this method is _extremely_ hacky. More importantly, it works.