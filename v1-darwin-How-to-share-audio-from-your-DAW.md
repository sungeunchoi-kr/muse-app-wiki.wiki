HI In order to share audio from your DAW, start by selecting Muse Audio Share (System Audio) from Muse’s Overview or Audio settings. (Pics 1 and 2)
Once properly shared, you will see Muse Audio Share in the Sidebar input list (pic 3)

[Test Link](https://www.google.com/)

!!MuseSystemAudioDeviceButton

!!MacAudioMidiSetup

![01-muse-settings-overview](https://user-images.githubusercontent.com/9122684/138826652-c6c23bd1-05ab-41ca-bd3a-afd48f7c9a7f.jpg)

After you select Muse Audio Share in the Muse app, you will have to set Muse Audio Share as your DAW’s output.
To do this, set the output by opening your DAW’s audio settings. (Cubase users can follow the Cubase tutorial here)

![windows-pic-1](https://user-images.githubusercontent.com/9122684/138988409-79c2970b-dc32-4b70-88b3-977722485f32.jpg)

Open DAW Settings,
Click Audio settings
Select Muse Audio Share as the output

Now that you’re properly set up you should be able to share audio from anywhere on your computer with the session
NOTE: when using Muse Audio Share, Local Loopback should be enabled so that you can also hear the audio. Local Loopback should only be disabled when using Muse Multi-Output.
Muse does this automatically for you, but to manually enable or disable local loopback, open Muse settings, click the Audio tab, click “disable automatic loopback management” and click the switch next to Muse Audio Share to toggle loopback on or off 
(Loopback pic)

![windows-pic-2](https://user-images.githubusercontent.com/9122684/138911123-3f60fba2-b54f-4122-83e1-175f782d55c0.gif)

How to share audio from your DAW with NO delay (for musicians)

SUMMARY
1. Create Muse Multi-Output in Audio MIDI Setup
2. Select Muse Audio Share from Muse audio settings
3. Disable Local Loopback in Muse audio settings
4. Select Muse Multi-Output as your DAW audio output 

In order to share audio from your DAW with no latency, you will have to use the Muse Multi-Output device instead of Muse Audio Share.

- Start by opening Audio MIDI Setup, you can find it in Applications > Utilities, or you can search for it in Finder (multi-output1-multi-output2)
- If you don’t see the list of audio devices, verify that Audio Devices is enabled in Audio MIDI Setup > Window > Audio Devices (multi-output3)
- Once you see the list of audio devices, if you don’t see Muse Multi-Output, you will need to manually create it and name it Muse Multi-Output. 
- You can do this by clicking the plus (+) sign at the bottom left of the Audio MIDI Setup window, then click “Create Multi-Output Device” (multi-output4)
- Once created, double click the name to rename it to “Muse Multi-Output” (multi-output5)

To properly configure the Multi-Output device, it’s important to follow these directions or it may not work properly.
1. Set the Master Device to be your computer’s built-in output. In this case, it is MacBook Pro Speakers since these are the speakers built-in to my machine
2. Select Muse Audio Share from the list in the Multi-Output device, and enable “Drift Correction” 
3. Select your desired Output, such as your external speakers, an audio interface, etc. In this case, it is AudioBox USB
4. If you do not intend on playing audio through computer’s built-in output, click the built-in output from the list on the left, and select “Mute” on this device (multi-output6)
5. Lastly, if you would like Muse to automatically configure Local Loopback, right click Muse Multi-Output and select “Use This Device For Sound Output”  (multi-output7)

In the end, the Muse Multi-Output device should look like this (multi-output final)


Now that Muse Multi-Output is properly configured, you will have to select Muse Audio Share from Muse settings

In order to share audio from your DAW, start by selecting Muse Audio Share (System Audio) from Muse’s Overview or Audio settings. (Pics 1 and 2)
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
