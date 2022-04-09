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
| | |
| -- | -- |
|TC ID | REG.BTN.01|
|Purpose |'Register' button and there will open register page 
| Requirements |3.2.6 |
 | Priority |High  |
| Estimated Time Needed |Less than 1 minute  |
| Dependency | Register page should be displayed|  
| Setup |Register page should be accessible.|  
|  Procedure |Click on the Register Page.  
| Cleanup|Logout |

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.02|
|Purpose	|Enter non-existing username and non-existing email with valid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter a non-existing username <br> Enter a non-existing email  <br> Enter a valid password <br> Press Register button. 
|Cleanup	|Refresh|
<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.03|
|Purpose	|Enter non-existing username and non-existing email with invalid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter a non-existing username <br> Enter a non-existing email  <br> Enter a invalid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.04|
|Purpose	|Enter existing username and non-existing email with valid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter an existing username <br> Enter a non-existing email  <br> Enter a valid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.05|
|Purpose	|Enter existing username and non-existing email with invalid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter an existing username <br> Enter a non-existing email  <br> Enter a invalid password <br> Press Register button. 
|Cleanup	|Refresh|
<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.06|
|Purpose	|Enter non-existing username and existing email with valid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter a non-existing username <br> Enter a existing email  <br>Enter a valid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.07|
|Purpose	|Enter non-existing username and existing email with invalid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter a non-existing username <br> Enter a existing email  <br>Enter a invalid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.08|
|Purpose	|Enter existing username and existing email with valid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter an existing username <br> Enter a existing email <br> Enter a valid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.09|
|Purpose	|Enter existing username and existing email with invalid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter an existing username <br> Enter a existing email <br> Enter a invalid password <br> Press Register button. 
|Cleanup	|Refresh|
<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.10|
|Purpose	|Leave the username or email or password fields blank.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Leave the blank all the fields <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | LOG.BTN.01|
|Purpose	|Select ‘Login’ button and there will open login page.
|Requirements	|3.2.5
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Login page should be displayed.
|Setup	|Login page should be accessible.
|Procedure	|Click on the Login Page.  
|Cleanup	|Logout |

<br> <br>
| | |
| -- | -- |
|TC ID | LOG.BTN.02|
|Purpose	|Enter existing username with invalid password.
|Requirements	|3.2.5
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Login page should be displayed.
|Setup	|Login page should be accessible.
|Procedure	|Click on the Login Page. <br> Enter an existing username <br> Enter a invalid password <br> Press Login button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | LOG.BTN.03|
|Purpose	|Enter non-existing username with invalid password.
|Requirements	|3.2.5
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Login page should be displayed.
|Setup	|Login page should be accessible.
|Procedure	|Click on the Login Page. <br> Enter a non-existing username <br> Enter a invalid password <br> Press Login button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | LOG.BTN.04|
|Purpose	|Enter existing username with valid password.
|Requirements	|3.2.5
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Login page should be displayed.
|Setup	|Login page should be accessible.
|Procedure	|Click on the Login Page. <br> Enter an existing username <br> Enter a valid password <br> Press Login button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | LOG.BTN.05|
|Purpose	|Enter non-existing username with valid password.
|Requirements	|3.2.5
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Login page should be displayed.
|Setup	|Login page should be accessible.
|Procedure	|Click on the Login Page. <br> Enter a non-existing username <br> Enter a valid password <br> Press Login button. 
|Cleanup	|Refresh|
<br> <br>
| | |
| -- | -- |
|TC ID | SRCH.BTN.01|
|Purpose	|Search for existing game name.
|Requirements	|3.2.9
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Search button should be displayed.
|Setup	|Search button should be accessible.
|Procedure	|Click on the Search Button. <br> Enter an existing game name<br>  Press Search button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | SRCH.BTN.02|
|Purpose	|Search for non-existing game name.
|Requirements	|3.2.9
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Search button should be displayed.
|Setup	|Search button should be accessible.
|Procedure	|Click on the Search Button. <br> Enter a non-existing game name<br>  Press Search button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | SRCH.BTN.02|
|Purpose	|Search for existing game tag.
|Requirements	|3.2.9
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Search button should be displayed.
|Setup	|Search button should be accessible.
|Procedure	|Click on the Search Button. <br> Enter an existing game tag<br>  Press Search button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | SRCH.BTN.02|
|Purpose	|Search for non-existing game tag.
|Requirements	|3.2.9
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Search button should be displayed.
|Setup	|Search button should be accessible.
|Procedure	|Click on the Search Button. <br> Enter a non-existing game tag<br>  Press Search button. 
|Cleanup	|Logout|
<br> <br>
| | |
| -- | -- |
|TC ID | REC.BTN.01|
|Purpose	|Select 'Get Recommendation' button and there will open this page.
|Requirements	|3.2.17
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Get Recommendation button should be displayed.
|Setup	|Get Recommendation button should be accessible.
|Procedure	|Click on the Get Recommendation Button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | RATE.GMS.01|
|Purpose	|Rate the games.
|Requirements	|3.2.10
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Rate Games button should be displayed.
|Setup	|Rate Games button should be accessible.
|Procedure	|Click on the Rate Games. <br> Rate the games. <br> Click save button.
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | RATE.GMS.02|
|Purpose	|Leave the rating area empty.
|Requirements	|3.2.10
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Rate Games button should be displayed.
|Setup	|Rate Games button should be accessible.
|Procedure	|Click on the Rate Games. <br> Leave the rate area empty. <br> Click save button.
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | PRFL.BTN.01|
|Purpose	|Select 'Profile' button and there will open this page
|Requirements	|3.2.4
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Profile button should be displayed.
|Setup	|Profile  button should be accessible.
|Procedure	|Click on the Profile button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | DLT.GMS.01|
|Purpose	|Delete existing games.
|Requirements	|3.2.1
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Delete button should be displayed.
|Setup	|Delete button should be accessible.
|Procedure	|Click on the game profile <br> Click on the Delete button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | ADD.GMS.01|
|Purpose	|Delete existing games.
|Requirements	|3.2.2
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Add button should be displayed.
|Setup	|Add button should be accessible.
|Procedure	|Click on the Add games button. <br> Add game's information. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | EDIT.GMS.01|
|Purpose	|Select ‘Edit Liked Games’ button and there will open this page.
|Requirements	|3.2.8
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Edit Liked Games button should be displayed.
|Setup	|Edit Liked Games button should be accessible.
|Procedure	|Click on the Edit Liked Games button.
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | EDIT.GMS.02|
|Purpose	|Change the liked games.
|Requirements	|3.2.8
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Edit Liked Games button should be displayed.
|Setup	|Edit Liked Games button should be accessible.
|Procedure	|Click on the Edit Liked Games button. <br> Change the liked games. <br> Save changes. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | EDIT.TAGS.01|
|Purpose	|Select ‘Edit Liked Tags’ button and there will open this page.
|Requirements	|3.2.12
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Edit Liked Tags button should be displayed.
|Setup	|Edit Liked Tags button should be accessible.
|Procedure	|Click on the Edit Liked Tags button.
|Cleanup	|Refresh|
<br> <br>
| | |
| -- | -- |
|TC ID | EDIT.TAGS.02|
|Purpose	|Change the liked tags.
|Requirements	|3.2.12
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Edit Liked Tags button should be displayed.
|Setup	|Edit Liked Tags button should be accessible.
|Procedure	|Click on the Edit Liked Tags button. <br> Change the liked Tags. <br> Save changes. 
|Cleanup	|Refresh|

# 8. Test Results
Test implementations are not yet complete.



Test implementations are not yet complete.
