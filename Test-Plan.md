# 1. Introduction
## 1.1 Overview
In this test plan, ambiance video player system called Ambilight Media Player will be tested. With this test plan, the functional and performance requirements of the system will be tested. Requirements, functions and more details were previously specified in the SRS and SDD documents.
## 1.2 Scope
This document contains the test plan of the use cases. In this document, we have provided information on how our test criteria will be and how we will apply them.
## 1.3 Terminology
| Term 				| Definition |
| --- | --- |
|RS	|Recommendation System|
|TP	|Test Plan|
|SRS	|Software Requirements Specification|
|SDD	|Software Design Document|
# 2. FEATURES TO BE TESTED
In this section, we will provide general information about the features to be tested. For each feature mentioned here, there will be a Test Design Specification.
## 2.1 Most Recently Right Button (MRRB.BTN)
It allows users to go to the next video among the opened videos while using the program.
## 2.2 Most Recently Left Button (MRLB.BTN)
It allows users to go to the previously video among the opened videos while using the program.
## 2.3 Volume Open/Mute Button (VOMB.BTN)
It allows users to mute and unmute the video while watching a video using the program. If the user wishes, he can adjust the volume by drag and drop using the scrollbar next to this button.
## 2.4 Fast Rewind Button (FRB.BTN)
It allows users to fast rewind the video while watching a video using the program. If the user wishes, he can adjust the video to the desired time using the drag and drop method using the slide bar just below the video.
## 2.5 Fast Forward Button (FFB.BTN)
It allows users to fast forward the video while watching a video using the program. If the user wishes, he can adjust the video to the desired time using the drag and drop method using the slide bar just below the video.
## 2.6 Play/Pause Button (PPB.BTN)
It allows users to pause and play the video while watching the video using the program.
## 2.7 Fullscreen Button (FSB.BTN)
While users are watching the video using the program, it ensures that the video fits on the entire screen.
## 2.8 Open Video File Button (OVFB.BTN)
When users want to watch a video using the program, it allows the video file to be added to the program.
## 2.9 Show Settings Button (SSB.BTN)
It allows users to make the necessary settings to use the program. This button opens a window and the settings are made in the new window that opens.
## 2.10 About Us Button (AUB.BTN)
It allows users to get information about the manufacturers of the program. This button displays the about us text in a new window.
## 2.11 Exit Button (EB.BTN)
It allows users to safely close the program.
# 3. FEATURES NOT TO BE TESTED
Performance will not be tested. With this test plan, no loading tests will be applied to the system.
# 4. ITEM PASS/FAIL CRITERIA
## 4.1 Exit Criteria
The system will be considered successful when it fulfills the functions we have determined beforehand. These functions are explained in detail in our SRS and SDD documentation.
# 5. REFERENCES
[1] AMP_SRS, 8 Dec, 2021. Available:
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification <br>
[2] AMP_SDD, 4 Jan, 2021. Available: 
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description <br> <br>
# 6. TEST DESIGN SPECIFICATIONS
## 6.1 Most Recently Right Button (MRRB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|MRRB.BTN.01	|3.2.1	|M	|Select 'Most Recently Right' button and there will show left side page.
## 6.2 Most Recently Left Button (MRLB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|MRRB.BTN.01	|3.2.2	|M	|Select 'Most Recently Left' button and there will show left side page.
## 6.3 Volume Open/Mute Button (VOMB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|VOMB.BTN.01	|3.2.3	|M	|Select the 'Volume Open' button and unmute the watched video.
|VOMB.BTN.02	|3.2.3	|M	|Select the 'Volume Mute' button and mute the watched video.
## 6.4 Fast Rewind Button (FRB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|FRB.BTN.01	|3.2.4	|M	|Select the 'Fast Rewind' button and have the watched video rewind.
## 6.5 Fast Forward Button (FFB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|FFB.BTN.01	|3.2.5	|M	|Select the 'Fast Forward' button and have the watched video forward.
## 6.6 Play/Pause Button (PPB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|PPB.BTN.01	|3.2.6	|M	|Select the 'Play' button and play the video.
|PPB.BTN.02	|3.2.6	|M	|Select the 'Pause' button and play the video.
## 6.7 Fullscreen Button (FSB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|FSB.BTN.01	|3.2.7	|M	|Select the 'Fullscreen' button and fit the video to full screen.
## 6.8 Open Video File Button (OVFB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|OVFB.BTN.01	|3.2.8	|H	|Select the 'Open File' button and make sure the video opens without any problems.
## 6.9 Show Settings Button (SSB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|SSB.BTN.01	|3.2.9	|H	|Select the 'Show Settings' button and make sure the required settings are set correctly.
|SSB.BTN.02	|3.2.9	|H	|Select bulb count from the drop-down menu
|SSB.BTN.03	|3.2.9	|H	|Get the IP Addresses of the bulbs by clicking the Discover Bulbs button.
|SSB.BTN.04	|3.2.9	|H	|Enter the IP Addresses in the text fields.
|SSB.BTN.05	|3.2.9	|H	|Save the settings by clicking the Save Settings button.
|SSB.BTN.06	|3.2.9	|H	|Save the settings by clicking the Save Settings button.
|SSB.BTN.07	|3.2.9	|H	|Exit settings panel by clicking the Cancel button.
## 6.10 About Us Button (AUB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|AUB.BTN.01	|3.2.10	|M	|Select the 'About Us' button and confirm the window open.
## 6.11 Exit Button (EB.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|EB.BTN.01	|3.2.11	|M	|Select the 'EXIT' button and confirm the window close.

# 7. Detailed Test Cases

<html>
<body>
<!--StartFragment-->

TC ID | MRRB.BTN.01
-- | --
Purpose | Go to recent video stays below the current video.
Requirements | There should be recent videos.
Priority | M
Estimated Time Needed | 1 sec
Dependency | A valid video on system.
Setup | System should be running
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

TC ID | MRLB.BTN.01
-- | --
Purpose | Go to recent video stays above the current video.
Requirements | There should be recent videos.
Priority | M
Estimated Time Needed | 1 sec
Dependency | A valid video on system.
Setup | System should be running
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

TC ID | VOMB.BTN.01
-- | --
Purpose | Unmute the video.
Requirements | There should be a playing video.
Priority | M
Estimated Time Needed | 1 sec
Dependency | A valid video on system.
Setup | System should be running and video should be playing.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

TC ID | VOMB.BTN.02
-- | --
Purpose | Mute the video.
Requirements | There should be a playing video.
Priority | M
Estimated Time Needed | 1 sec
Dependency | A valid video on system.
Setup | System should be running and video should be playing.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment-->

TC ID | FRB.BTN.01
-- | --
Purpose | Fast rewind the video.
Requirements | There should be a playing video.
Priority | M
Estimated Time Needed | 1 sec
Dependency | A valid video on system.
Setup | System should be running and video should be playing.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

TC ID | FFB.BTN.01
-- | --
Purpose | Fast forward the video.
Requirements | There should be a playing video.
Priority | M
Estimated Time Needed | 1 sec
Dependency | A valid video on system.
Setup | System should be running and video should be playing.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | PPB.BTN.01
-- | --
Purpose | Play the selected video.
Requirements | There should be a an imported video.
Priority | M
Estimated Time Needed | 1 sec
Dependency | A valid video on system explorer.
Setup | System should be running and there must be a video on system explorer.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

TC ID | PPB.BTN.02
-- | --
Purpose | Pause the selected video.
Requirements | There should be a an imported video.
Priority | M
Estimated Time Needed | 1 sec
Dependency | A valid video on system.
Setup | System should be running and video should be playing.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | FSB.BTN.01
-- | --
Purpose | Fit the video to fullscreen in correct resolutions.
Requirements | There should be a an imported video.
Priority | M
Estimated Time Needed | 1 sec
Dependency | A valid video on system.
Setup | System should be running and video should be selected.
Cleanup | Double click or reuse of FSB.BTN.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | OVFB.BTN.01
-- | --
Purpose | Open the selected video.
Requirements | There should be a video on system explorer.
Priority | H
Estimated Time Needed | 1 sec
Dependency | A valid video on system.
Setup | There should be a video on system explorer.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | SSB.BTN.01
-- | --
Purpose | Display the settings menu.
Requirements | Program should be running.
Priority | H
Estimated Time Needed | 1 sec
Dependency | Settings.ini
Setup | Settings file can be called or should be created by system automatically.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | SSB.BTN.02
-- | --
Purpose | Select the number of bulbs which user has.
Requirements | Program should be running.
Priority | H
Estimated Time Needed | 1 sec
Dependency | Settings.ini
Setup | Number of bulbs shold be known by user.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | SSB.BTN.03
-- | --
Purpose | Get the IP Addresses of bulbs.
Requirements | Program should be running and bulbs should be connected to Wi-Fi.
Priority | H
Estimated Time Needed | 1 sec
Dependency | Settings.ini
Setup | Bulbs should be connected to Wi-Fi and defined with IP Addresses.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | SSB.BTN.04
-- | --
Purpose | Input the IP Addresses of bulbs.
Requirements | Program should be running and bulbs should be connected to Wi-Fi.
Priority | H
Estimated Time Needed | 1 sec
Dependency | Settings.ini
Setup | Bulbs should be connected to Wi-Fi and defined with IP Addresses.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | SSB.BTN.05
-- | --
Purpose | Save the defined settings.
Requirements | Program should be running and changes should be done.
Priority | H
Estimated Time Needed | 1 sec
Dependency | Settings.ini
Setup | Bulb settings should be changed.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | SSB.BTN.06
-- | --
Purpose | Close the settings panel without saving changes.
Requirements | Program should be running.
Priority | H
Estimated Time Needed | 1 sec
Dependency | Settings.ini
Setup | System should be running.
Cleanup | Shut down the Ambilight Media Player.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | AUB.BTN.01
-- | --
Purpose | Display the contributors and the features of project.
Requirements | Program should be running.
Priority | L
Estimated Time Needed | 1 sec
Dependency | Content in about us.
Setup | Contributors and features should be defined.
Cleanup | Close button at top right.

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->

TC ID | EB.BTN.01
-- | --
Purpose | Shut down the Ambilight Media Player.
Requirements | Program should be running.
Priority | M
Estimated Time Needed | 1 sec
Dependency | -
Setup | Program should be running.
Cleanup | Close button at top right.

<!--EndFragment-->
</body>
</html>