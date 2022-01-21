Because of limitations with Cubase, there is some additional setup required to share Audio from your DAW.

In order to share audio from Cubase, you will have to create an Aggregate Device, and then a group inside Cubase.

1\. Select Muse Audio Share (System Audio) below or from Muse’s Overview or Audio settings. 

!!MuseSystemAudioDeviceButton



2\. Create an Aggregate Device in Audio MIDI Setup

Open Audio MIDI Setup by clicking the link below or by navigating to the app in Finder > Applications > Utilities

!!MacAudioMidiSetup

![multi-output1-2](https://user-images.githubusercontent.com/7818811/138992897-22e45526-0b89-44d6-ac9b-4d33e4020506.gif)

If you don't see the list of audio devices, open the Audio Devices window and select Show Audio Devices from the Windows drop down menu in Audio MIDI Setup.

![show audio midi](https://user-images.githubusercontent.com/7818811/139167960-84e56411-e325-4199-9426-ff6a2a2b3e97.png)

Create an Aggregate Device by clicking the + icon at the bottom left of the window, then select "Create Aggregate Device".

(UPDATE)
![create multi output](https://user-images.githubusercontent.com/7818811/139167953-32362ba0-3b7c-40ee-a65b-6750172a67c0.png)


3\. Configure Aggregate Device

- Select the Aggregate Device in the list to the left
- Select Muse Audio Share and the other audio devices that you want to access in Cubase (such as your external speakers, an audio interface, etc.)
- Enable "Drift Correction" for Muse Audio Share. It's highly recommended that you enable Drift Correction for all devices except the Master Device/Clock Source

In the end, the Aggregate Device should look like this:

(UPDATE)
![multi-output-configured](https://user-images.githubusercontent.com/7818811/139167935-64a9eea4-2e48-4833-9977-30be78ef2346.png)

4\. ???????Disable Local Loopback in Muse Audio Settings

If you want Muse to automatically configure Local Loopback, open Audio MIDI Setup, right click Muse Multi-Output in the list to the left, and select "Use This Device For Sound Output"

![multi-output7](https://user-images.githubusercontent.com/7818811/138998708-a88439f3-a610-4d05-8963-ad980e2eec1a.png)

???????????Local Loopback should be DISABLED when using Muse Multi-Output. This will prevent an echo.
If Muse is automatically configuring Local Loopback, you will see that Local Loopback is DISABLED under Muse Audio Share in the Sidebar input list

![loopback-off-sidebar](https://user-images.githubusercontent.com/7818811/139000580-7f469604-036f-4c4e-a57a-86ae4fef92d8.png)

If Local Loopback is still enabled, you will need to manually disable it.

To manually enable or disable Local Loopback, open Muse settings, click the Audio tab, click “disable automatic loopback management” and click the switch next to Muse Audio Share to toggle loopback on or off.

![loopback-off](https://user-images.githubusercontent.com/7818811/138992844-f3d19289-f3b8-428e-b833-e000f8275303.gif)

5\. Select the Aggregate Device as your DAW's audio output 

Studio Menu > Studio Setup > Audio System > ASIO Driver

![DAW1-3](https://user-images.githubusercontent.com/7818811/138992838-b9f594ba-8f90-41d2-91af-fa7844780615.gif)


Now everyone in the session should be able to hear your DAW, and you won’t hear an echo or playback delay