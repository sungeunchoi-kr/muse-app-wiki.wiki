In order to share audio from your DAW with no latency, you will have to use the Muse Multi-Output device instead of Muse Audio Share.

1\. Select Muse Audio Share (System Audio) below or from Muse’s Overview or Audio settings. 

!!MuseSystemAudioDeviceButton



2\. Create Muse Multi-Output in Audio MIDI Setup

Open Audio MIDI Setup by clicking the link below or by navigating to the app in Finder > Applications > Utilities

!!MacAudioMidiSetup

![multi-output1-2](https://user-images.githubusercontent.com/7818811/138992897-22e45526-0b89-44d6-ac9b-4d33e4020506.gif)

If you don't see the list of audio devices, open the Audio Devices window and select Show Audio Devices from the Windows drop down menu in Audio MIDI Setup.

(update)
![multi-output3](https://user-images.githubusercontent.com/7818811/138993517-9def486d-0307-41b1-a718-cc9f65285fab.png)

If you already see Muse Multi-Output in the list, skip to step 3. Configure Muse Multi-Output

If you don't see Muse Multi-Output in the list already, create a Multi-Output device by clicking the + icon at the bottom left of the window, then select Create Multi-Output Device.

![multi-output4](https://user-images.githubusercontent.com/7818811/138998695-1eb63508-772a-4401-b207-9cf13801859c.png)

Once created, double click the name to rename it to "Muse Multi-Output"

![multi-output5](https://user-images.githubusercontent.com/7818811/138998699-abf02510-4136-4988-875a-32b8d9872875.png)

3\. Configure Muse Multi-Output

To properly configure Muse Multi-Output, it's important to follow these directions or it may not work properly.
- Select the Muse Multi-Output device in the list to the left
- Set the Master Device to be your computer's built-in output (sometimes called MacBook Pro Speakers or similar) and make sure it's at the top of the list. 
- Select Muse Audio Share and the other audio devices that you want to share audio to (such as your external speakers, an audio interface, etc.)
- Enable "Drift Correction" for Muse Audio Share. It's highly recommended that you enable Drift Correction for all devices except the Master Device/Clock Source

In the end, the Muse Multi-Output device should look like this:

![multi-output final](https://user-images.githubusercontent.com/7818811/138998673-559b27ee-0e1f-4362-ba44-51a140b1d8f8.png)

NOTE: If you do NOT intend on playing audio through the computer's built-in output, click the built-in output from the list on the left, and select "Mute" on this device. Otherwise, audio will also play from your built-in speakers.

![multi-output6](https://user-images.githubusercontent.com/7818811/138998703-d12b2b44-8e10-4662-b3fd-6f9640c5efdb.png)


4\. Disable Local Loopback in Muse Audio Settings

If you want Muse to automatically configure Local Loopback, open Audio MIDI Setup, right click Muse Multi-Output in the list to the left, and select "Use This Device For Sound Output"

![multi-output7](https://user-images.githubusercontent.com/7818811/138998708-a88439f3-a610-4d05-8963-ad980e2eec1a.png)

Local Loopback should be DISABLED when using Muse Multi-Output. This will prevent an echo.
If Muse is automatically configuring Local Loopback, you will see that Local Loopback is DISABLED under Muse Audio Share in the Sidebar input list

![loopback-off-sidebar](https://user-images.githubusercontent.com/7818811/139000580-7f469604-036f-4c4e-a57a-86ae4fef92d8.png)

If Local Loopback is still enabled, you will need to manually disable it.

To manually enable or disable Local Loopback, open Muse settings, click the Audio tab, click “disable automatic loopback management” and click the switch next to Muse Audio Share to toggle loopback on or off.

![loopback-off](https://user-images.githubusercontent.com/7818811/138992844-f3d19289-f3b8-428e-b833-e000f8275303.gif)

5\. Select Muse Multi-Output as your DAW audio output 

Then set Muse Multi-Output as your DAW’s output.
To do this, set the output by opening your DAW’s audio settings. (Cubase users can follow the Cubase tutorial here)
(Pics DAW1, DAW2, DAW3)

Open DAW Settings,
Click Audio settings
Select Muse Multi-Output as the output


Now everyone in the session should be able to hear your DAW, and you won’t hear an echo or playback delay
[Test Link](https://www.google.com/)