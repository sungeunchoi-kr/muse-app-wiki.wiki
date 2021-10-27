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

![multi-output4](https://user-images.githubusercontent.com/7818811/138993932-f9083eb8-cf64-4b08-8d3e-3e2cfb1c925a.png)

Once created, double click the name to rename it to "Muse Multi-Output"

3\. Configure Muse Multi-Output

To properly configure Muse Multi-Output, it's important to follow these directions or it may not work properly.
- Select the Muse Multi-Output device in the list to the left
- Set the Master Device to be your computer's built-in output (sometimes called MacBook Pro Speakers or similar) and make sure it's at the top of the list. 
- Select Muse Audio Share and the other audio devices that you want to share audio to (such as your external speakers, an audio interface, etc.)
- Enable "Drift Correction" for Muse Audio Share. It's highly recommended that you enable Drift Correction for all devices except the Master Device/Clock Source
- Lastly, if you want Muse to automatically configure Local Loopback, right click Muse Multi-Output and select "Use This Device For Sound Output"

(pic)

In the end, the Muse Multi-Output device should look like this:

(pic)

NOTE: If you do NOT intend on playing audio through the computer's built-in output, click the built-in output from the list on the left, and select "Mute" on this device. Otherwise, audio will also play from your built-in speakers.

(pic)


4\. Disable Local Loopback in Muse audio settings
5\. Select Muse Multi-Output as your DAW audio output 



Once properly shared, you will see Muse Audio Share in the Sidebar input list (pic 3)
Local Loopback should be OFF when using Muse Multi-Output. This will prevent an echo


To manually enable or disable local loopback, open Muse settings, click the Audio tab, click “disable automatic loopback management” and click the switch next to Muse Audio Share to toggle loopback on or off 
(Loopback pic)


Then set Muse Multi-Output as your DAW’s output.
To do this, set the output by opening your DAW’s audio settings. (Cubase users can follow the Cubase tutorial here)
(Pics DAW1, DAW2, DAW3)

Open DAW Settings,
Click Audio settings
Select Muse Multi-Output as the output


Now everyone in the session should be able to hear your DAW, and you won’t hear an echo or playback delay
[Test Link](https://www.google.com/)