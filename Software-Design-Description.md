# Software Design Description (SDD)

## Table of Contents
*   [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#introduction)
    *   [Purpose of This Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#purpose-of-this-document)
    *   [Scope of the Project](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#scope-of-the-project)
    *   [Glossary](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#glossary-definitions-acronyms-and-abbreviations)
    *   [Overview of the Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#overview-of-the-document)
*   [System Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#system-design)
    *   [Architectural Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#architectural-design)
    *   [Problem Description](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#problem-description)
    *   [Technologies Used](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#technologies-used)
    *   [Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#activity-diagram)
    *   [Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#class-diagram)
    *   [Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#sequence-diagram)
*   [User Interface Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#user-interface-design)
    *   [Main Menu](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#main-menu)
    *   [Video-Play Menu](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#video-play-menu)
    *   [Bulb Connection Toggle Menu](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#bulb-connection-toggle-menu)
*   [Use Case Realization](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#use-case-realization)
    *   [Brief Description of Figure](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#brief-description-of-figure)
        *   [Graphical User Interface](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#graphical-user-interface)
        *   [Sound Design](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description#sound-design)
*   [Conclusion & Discussion](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Design-Description/#conclusion--discussion)



# Introduction

*   The purpose of this Software Design Document is to provide details and what kind of system software Ambilight Media Player should include. This document includes the working principles of the methods that we will develop.  The target audience of this project is users who want a cinema environment in their home. It aims to bring cinema ambiance and realism to your home by using smart bulbs. It is aimed to create an environment containing real world objects. This program mainly contains a single mode, but there are many situations that will vary according to the number of lamps. Although the system will make the definitions automatically, it will also offer the opportunity to make adjustments manually. Python software language and Yeelight API will be used in the system.The K-Means library will be used to calculate the color intensity and convert it to vectorial values. In the future process of our development, these techniques can be changed based on test results we received. Therefore, we will decide step by step as we receive outputs of our system.

## Purpose of This Document

*   The technical design for Ambilight Media Player is described in this Software Design Document. The primary goal of this document is to describe the technical vision for how the SRS document's requirements will be met. It will also give a general overview of the system's design architecture. As a result, this document covers all of the interfaces, diagrams, and interactions that we used during the project's development.

## Scope of the Project

   With this project, it is aimed to design and develop software that will enable users to maximize their cinema experience and provide an experience that will make them feel close to reality.
The following functionalities are included in our project:
   + Video switching and video playback
   + Adding bulbs to the system either automatically or manually is possible.
   + The ability to activate or deactivate the inputted lamps.
   + Ability to simultaneously buffer an opened movie, decompose its colors, and transmit it to the appropriate lamp Ambient lighting



## Glossary (Definitions, Acronyms, and Abbreviations)

<table>
	<tbody>
		<tr>
			<th><span style="font-weight: 400;">TERM</span></th>
			<td>DEFINITION</td>
		</tr>
		<tr>
			<th><span style="font-weight: 400;">Ambilight</span></th>
			<td>The TV&#39;s edges have lamps that light up the wall in the same colors as the screen. This makes the screen appear larger while also making watching TV in the dark less straining on the eyes.</td>
		</tr>
		<tr>
			<th><span style="font-weight: 400;">SDD</span></th>
			<td>It is the document that explains the software project&#39;s design.</td>
		</tr>
		<tr>
			<th><span style="font-weight: 400;">UML Diagram</span></th>
			<td>It is a modeling language that is used in software engineering to visualize the structure of a system.</td>
		</tr>
		<tr>
			<th><span style="font-weight: 400;">Python</span></th>
			<td>Python is a computer programming language often used to build websites and software, automate tasks, and conduct data analysis.</td>
		</tr>
		<tr>
			<th><span style="font-weight: 400;">Yeelight / API</span></th>
			<td>Yeelight Smart LED Bulb is an affordable color LED bulb that user can control.&nbsp;Yeelight Python library is a small library that lets user control bulbs over Wi-Fi.&nbsp;</td>
		</tr>
		<tr>
			<th><span style="font-weight: 400;">K-Means</span></th>
			<td>Kmeans is an Iterative algorithm that divides a group datasets into subgroups based on the similarity and their mean distance from the centroid of that particular subgroup.</td>
		</tr>
		<tr>
			<th><span style="font-weight: 400;">Scrum</span></th>
			<td>Scrum is a software engineering application development method.</td>
		</tr>
		<tr>
			<th><span style="font-weight: 400;">Sprint</span></th>
			<td>A sprint is a timed period during which a scrum team works to complete a specific amount of work.</td>
		</tr>
		<tr>
			<th><span style="font-weight: 400;">Management of Risk</span></th>
			<td>During the construction phase of a project, it is a way of classifying, evaluating, and managing dangers to the project.</td>
		</tr>
	</tbody>
</table>


## Overview of the Document

*   The SDD is divided into partitions, and the contents of each partition are listed below. Part 2 is the systemdesign section, which describes the diagrams that comprise the system and architectural design of the project stages, displays design features, and explains the diagrams that comprise the system's exceptions and conditions. The third part User Interface Design. Part 4 is Use Case Realization. In this section, the block diagram of the system is drawn and briefly explained. The last part is about the Conclusion & Discussion. 

# System Design
*   This system design section includes the Architectural Design of the system, the definition of the problem, which technologies are used, User Interface Design, and Hardware Design. Also, it contains various diagrams such as Sequence Diagram, Activity Diagram, Data Flow Diagram, Class Diagram.

## Architectural Design
*   In this section, we described the problem description, technologies used and diagrams of our architectural design. AMP system will include 3 main tasks. Figure-1 below shows the architectural design of AMP.<br>
![Architectural Design](https://github.com/utkuy-ceng/srs-pictures/blob/main/Critical-to-quality_tree_1_35.png)

## Problem Description
*   Eye strain occurs when people spend watching something on the television or computer daily, and these cause various discomforts.
In a home cinema room lighting condition Ambilight can reduce eye strain in 60-90% of the people dependent on the Ambilight setting.
Viewing with Ambilight is experienced by most viewers as more pleasant and comfortable for the eyes than without it.
Whether you're gaming, watching your favorite programs or listening to music, Ambilight Media Player is designed to create an immersive entertainment experience with intelligent bulbs.

## Technologies Used
All of the hardware products we use in our system are listed below:
* LG 47LA620S Full HD (FHD) TV
* Abra A7 V13.1 17,3" Laptop
* 4 piece of Xiaomi Yeelight 1s YLDP13YL Rgbw Akıllı Led Ampül (3rd GEN)
* UGREEN HDMI Cable 4K 6FT Braided High Speed HDMI Cord 18Gbps 
* Lamp Holders
* Hotspot providing 2.4Ghz internet access

## Activity Diagram
Figure-1 below shows the activity diagram of AMP
![Activity Diagram](https://static.wixstatic.com/media/6b165c_da4bc56df66a43f7999983d15aca7fa0~mv2.jpg)


## Class Diagram
Figure-2 below shows the class diagram of AMP. <br>

![Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/blob/main/docs/version5uml.png)

## Sequence Diagram

# User Interface Design
In this section, we'll describe our designs for various use cases and what features each UI screen includes.
## Main Menu
Figure-3 below shows the main menu of AMP. <br><br>
![Main Menu](https://github.com/utkuy-ceng/srs-pictures/blob/main/MediaPlayerFirstTry.png)
<br>
In order to run any feature of AMP, the user must first select a video. For this reason, a video that is already in the system should be selected by using the open video button. When one of these options is selected, a video will appear on the screen to be played.

## Video-Play Menu
Figure-4 below shows the playing video of AMP.<br>
![VideoPlay](https://github.com/utkuy-ceng/srs-pictures/blob/main/PlayVideo.png)
<br>
After the video starts to play, the threads can be automatically searched on the network and discovered on the network thanks to the Yeelight API library. Or manually, IP addresses can be entered and activated automatically.

## Bulb Connection Toggle Menu
Figure-5 below shows the hidden connection settings menu of AMP.<br>
![ToggleMenu](https://github.com/utkuy-ceng/srs-pictures/blob/main/HiddenMenu.png)
<br>
The user can open the lamp connection settings menu, which is turned off, using the red button. You can adjust the sound settings from the button shown in green. He can activate whichever lamps he wants from the part shown in blue. It can enter the IP addresses of the lamps manually or automatically from the section shown in purple. After recording them, he can enjoy the environment by starting the video.

# Use Case Realization
## Brief Description of Figure
![ProgramMap](https://github.com/utkuy-ceng/srs-pictures/blob/main/Sitemap_Template_50.jpg)<br><br>
The components of the AMP Project are shown above in Figure 6. All designed systems of the program are shown in the block diagram in the figure. The subsystems of the system are divided into two subcomponents.

### Graphical User Interface
 
The GUI design explains the relationship between the actors and the system. There are four subsystems in this design: Main Menu, Connection Settings Menu, Test Selected Lamps and Save Settings. The Main Menu is a start page. The Settings Menu contains options for the IP adresses and activate buttons of bulbs, you can change and show the settings by clicking red button shown in Figure-5. Test Selected Lamps will send random color query to bulbs and they will reflect these colors. Save settings button will save the datas of bulbs and users so next time they will not be needed again.

### Sound Design
Sound design can be evaluated in two different classes. As Video Sound and Notification Sound. Video Sounds are sounds that vary depending on the video being played. Notification Sounds are the response sounds of the program when a certain action is taken from the program.

# Conclusion & Discussion
For the CENG407 coded graduation project, we explained the documentation process of the Ambilight Media Player project in detail in our report. The aim of this study is to create a product that works with smart lamps, is affordable and optimized, and will provide a good Ambilight environment with its synchronization. In the Literature Review, we searched for which algorithms, software languages and libraries we should use for our project. According to the results of our research, we will use Python, Yeelight API, K-Means, OpenCV, PyQt5. In our SRS document, we considered the requirements of our system and explained the necessary actions. We've identified use cases and schematics that show how the system will work. In our SDD document, we have determined the architecture of our interface, where we will perform the process of receiving, buffering, coloring and sending the image to the lamps over the network. In addition, we aimed to make our project more understandable and traceable by drawing diagrams showing our software architecture.

# References
