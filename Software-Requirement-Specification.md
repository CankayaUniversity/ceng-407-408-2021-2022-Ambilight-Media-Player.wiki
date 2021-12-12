# Software Requirement Specification (SRS)

## Table of Contents

*   [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#introduction)
*   [Purpose of This Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#purpose-of-this-document)
*   [Scope of the Project](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#scope-of-the-project)
*   [Glossary](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#glossary-definitions-acronyms-and-abbreviations)
*   [Overview of the Document](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#overview-of-the-document)
*   [Overall Description](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#overall-description)
    *   [Product Perspective](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#product-perspective)
    *   [Product Functions](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#product-functions)
    *   [User Classes and Characteristics](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#user-classes-and-characteristics)
        *   [User](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#user)
        *   [AMP](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#ambilight-media-player)
        *   [Smart Bulb](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#smart-bulb)
        *   [Screen](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#screen)
    *   [Operating Environment](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#operating-environment)
    *   [Constraints](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#constraints)
*   [Dependencies and Assumptions](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#Dependencies-andAssumptions)
    *   [Environment Conditions](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#Environment-Conditions)
    *   [Operating System](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#Operating-System)
    *   [Hardware](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#Hardware)
    *   [Software](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#Software)
*   [Requirement Specification](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#Requirement-Specification)
    *   [Interface Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#interfacerequirements)
        *   [User Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#userinterfaces)
        *   [Hardware Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#Hardware-Interfaces)
        *   [Software Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#softwareinterfaces)
        *   [Communication Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#communicationinterfaces)
        *   [Wi-Fi](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#wi-fi)
    *   [Detailed Description of Functional Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#detailed-description-of-functional-requirements)
        *   [Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#use-case-diagram)
        *   [Use Cases](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#use-cases)
    *   [Non-Functional Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#non-functional-requirements)
        *   [Performance Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#performance-requirements)
        *   [Safety Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#safety-requirements)
        *   [Security Requirements](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#security-requirements)
        *   [Software Quality Attributes](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#software-quality-attributes)
*   [References](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#references)

# Introduction

*   Ambilight is defined as the fluorescent technology on the rear edge of the television that can light up according to the colors on the screen. Ambilight televisions reflect the color of whatever is on the screen while watching a movie or playing a game on the TV in the evening. In Ambilight technology, the LED lights on the back of the television work in harmony with the screen. Whatever color is on the edges of the screen, the lights in that area are lit in the same color. Thus, the ambiance of the image you watch on television is strengthened and it is aimed to increase the pleasure you receive. These processes are realized thanks to the embedded system in televisions with Ambilight technology. It works simultaneously by reacting to color weights and transitions in certain areas of the screen. It works with the algorithm of capturing the image, processing and reflecting the color. The importance of coloring and visual beauty in today's living spaces is increasing day by day. We believe that its use will increase in the near future due to the need to keep up with the times and follow innovations closely. Our project will be designed with the aim of presenting the same process on monitors in a more accessible and less costly manner. In this part of the report, we explained our purpose, scope of our project, target audience characteristics, glossary and finally an overview of our SRS document.

## Purpose of This Document

*   In this project, our aim is to produce an alternative media player that works with Ambilight logic by using smart ambient lighting lamps. This media player will transmit the color illuminations of the current screen to the lamps and create an environment. It will detect the lamps in the network via the software and make them ready for use for the user. After the media file to be played is specified to the program, the video will start playing and the lamps will react instantly. In this way, we plan to create a product that is much more reasonable in terms of price compared to the technology used in televisions and can compete in terms of performance. While doing the project, we aim to design Ambilight Media Player using various software requirements such as Object Oriented Programming, Internetworking, Socket Programming. In the continuation of the project, we aim to test our system as a whole by using the smart ambient lighting lamps, which are the hardware part of Ambilight Media Player, simultaneously. We see it as our goal to detect the intensity of the colors in the media files according to the plots through the Ambilight Media Player software we will create, to ensure that the obtained color values are transmitted to the lamps determined through the system simultaneously, and to ensure that these processes continue in an uninterrupted cycle until the video is completed. While the system is running, it will take the codes of the colors that appear on the screen simultaneously with the media file and send it to the system. Thanks to the libraries and developer kits we will use, the right value of light will be reflected from the lamp at the right spot. This SRS document contains the project requirements and software requirements specification for Ambilight Media Player.

## Scope of the Project

*   This project aims to illuminate the environment by using the colors in these videos while watching videos from the computers that people use in their daily life and to provide this dynamically. Our project will not only provide ambient lighting according to the video provided, but also support the control of the lamps, which are located at four different angles, through the interface, through the software we will develop. It will be possible to switch between the videos in the source via the software and make sound adjustments. It will be worked on that the lamps on the network are automatically detected by the system and assigned to the lamps. The resulting product will be designed to appeal to all types of users. Thanks to its user-friendly interface, the user will be able to access all functions without the need to use an extra computer. After the lamps are placed in the sockets and defined in the network, the user will be able to have all the features found in Ambilight televisions by simply using the software. One of the aims of the project is to establish a system that is easily understandable to install and use. We aim to establish a mechanism where the user can perform tests and give feedback when necessary. In the first part of our project, we will concentrate on the software and perform the necessary programming processes to determine the colors on the screen, their intensity, the lamp to be transmitted according to their location, and to record and send them to the lamps simultaneously. In the next part of our project, we will include the hardware part and enable it to interact with the software we have prepared, and we will have simultaneous and multiple operations.

## Glossary (Definitions, Acronyms, and Abbreviations)

<table><tbody><tr><th><strong>TERM</strong></th><td><strong>DEFINITION</strong></td></tr><tr><th>Actor</th><td>An actor can be a user, or hardware that interacts with the system.</td></tr><tr><th>Windows</th><td>Windows is an operating system designed by Microsoft. The operating system is what allows user to use a computer.</td></tr><tr><th>Linux</th><td>Linux is a free, open-source operating system, released under the GNU General Public License (GPL).</td></tr><tr><th>Python</th><td>Python is a computer programming language often used to build websites and software, automate tasks, and conduct data analysis.</td></tr><tr><th>Yeelight / API</th><td>Yeelight Smart LED Bulb is an affordable color LED bulb that user can control.&nbsp;Yeelight Python library is a small library that lets user control bulbs over Wi-Fi.&nbsp;</td></tr><tr><th>K-Means</th><td>Kmeans is an Iterative algorithm that divides a group datasets into subgroups based on the similarity and their mean distance from the centroid of that particular subgroup.</td></tr><tr><th>PyQt5</th><td>PyQt is a GUI module that integrates the Qt C++ cross-platform framework to the Python language.</td></tr><tr><th>OpenCV</th><td>OpenCV is a large open-source library for image processing, computer vision, and machine learning.</td></tr><tr><th>Software Requirement Specification (SRS)</th><td>A document that provides comprehensive description of system’s functions, requirements, constraints, and conditions to be able to perform. This document is an SRS document.</td></tr></tbody></table>

## Overview of the Document

This document contains three main topics.

• The first topic gives information about the document, such as purpose of the document and the terms used in the article.

• The second topic introduces the system. Features of the functions used, user classes and requirements for creating the Ambilight Media Player system.

• The final title gives a detailed introduction to the requirements and explanations of the requirements in detail.

# Overall Description

This section will go over the main features and requirements of the Ambilight Media Player system.

## Product Perspective

The product is supposed to be an open source, under the GNU general Public License. There are two separate sections in our system as hardware and software. In our project, we will use computer science concepts such as image processing, computer vision, and machine learning. While using them, we will make use of the Python programming language. We will use Python IDLE throughout the development process. In addition, we will also benefit from several different development tools. In this section, we have summarized which features are included in terms of hardware and software. In our project, there are 4 Xiaomi Yeelight 1s YLDP13YL smart led bulbs, 4 E27 bulb holders, 1 monitor that supports 1920x1080 resolution that provides full HD quality screen display. We use Python IDLE and Pycharm as software development IDE. We use Yeelight's API library to run our code on the network. We aim to benefit from the functionality of libraries such as OpenCV, PIL (Python Imaging Library), PyQT5, Yeelight, K-Means in order to detect lamps and to realize continuous data flow. The information of the bulbs can be entered into the program manually or it can be requested to be detected and processed automatically by the program. A 2.4Ghz internet connection is required for the transfers in the network to be stable and supported by all tools in the system.

## Product Functions

**Open Video:** There is a media player embedded in the system. When the button is activated, it directs the user to select a media file from the file directory. After the video is selected, the program is ready to play the video on its own interface.

**Play Video:** It allows to play the video that is ready on the program. The video can be played regardless of whether the lamps are defined on the program.

**Pause Video:** It can pause the running video momentarily. If the lamps are connected, the lighting will continue to reflect the colors of the scene that is stopped momentarily.

**Stop Video:** Allows the video being played to be completely stopped and rewinded to the beginning.

**Go to the first scene:** Allows user to return to the first scene of the video that is running on the program.

**Go to the next scene:** Allows user to go to the next scene of the video that the program is working on.

**Go to the previous scene:** Allows the program to return to the previous scene of the video currently working on it.

**Go to the last scene**: Allows user to go to the last scene of the video that the program is working on.

**Full Screen:** Allows the video being played to fill the entire screen by formatting itself according to the screen resolutions of the desktop.

**Mute/On Sound:** Allows user to completely mute or unmute the currently playing video.

**Volume Setting:** Allows user to increase or decrease the volume of the video being played.

**Activate Bulbs:** It must be activated in order for the defined lamps to reflect color simultaneously with the video.

## User Classes and Characteristics

In this section, actors of our project are listed. There are 3 different actors in our project.

### User

User is the actor who is responsible for starting the program and getting the lamps ready for use. User's tasks are as follows:

*   Manually starts the Ambilight Media Player software.
*   Selects the media file to be played.
*   Makes lamps ready for use by making them available on the network via Ambilight Media Player.
*   Checks whether the lamps are working.
*   Runs the program.

### Ambilight Media Player

*   Ambilight Media Player is the actor that establishes the relationship between the user and the lighting system and ensures that the media file is processed and sent to the lamps. AMP’s tasks are as follows:
*   Makes the video playable on the interface after the media file is selected.
*   Performs the operations to play, pause, pause or rewind the video.
*   Finds and distinguishes the lamps on the network and records their IP addresses in the system.
*   By sending a pre-prepared fixed code to the lamps, makes them light up in a certain cycle and reports the result of the test.
*   While the video is playing, it records the color values on the screen in the background and processes these values and transmits them to the lamps correctly.

### Smart Bulb

Smart bulb is the actor that receives the color codes obtained from the video by AMP over the network and reflects the color of that code. Smart Bulb’s tasks are as follows:

*   Stays connected to the Network over Wi-Fi.
*   Simultaneously processes the color codes sent by the AMP and reflects it as light.

### Screen

Screen is the actor on which the program runs and the video plays.  
Screen’s tasks are as follows:

*   Allows display of operating system and program.
*   It performs the physical communication between the user and the software.

## Operating Environment

*   In order to perform the relevant functions, the characteristics of the system should be as follows:
*   The operating system on which the program is installed must be Windows or Linux. The operating system must be connected to electricity.
*   The operating system on which the program will run must be connected to the Internet.
*   Bulbs must be connected to the internet.
*   Bulbs and AMP must be on the same network.
*   Bulbs must be on.

## Constraints

This system is built on the extremely up-to-date PyQt5. Which bulb to use is decided by specifying that data exchange or data transmission will provide efficient performance. There are some restrictions for the system to work properly.

*   If no bulbs can be detected on the AMP, it will report this to the user as a warning.
*   If the selected media file is not suitable for playback, the user is warned.
*   Since our software is open source code, it is only allowed to be installed from a trusted source.
*   Bulbs and operating system must be connected to the internet via 2.4Ghz Wi-Fi.

## Dependencies and Assumptions

In this part, we have listed all of our system's dependencies and assumptions, along with brief explanations.

#### **Environment Conditions:**

The system will work properly while the operating system and hardware parts are smooth. The system may not work properly when there are weak internet connection, CPU shortage, unstable voltage etc. It is also assumed that the operating system is Linux.

#### **Operating System:**

The system will be supported by Windows and Linux. System must have 2.4GHz communication frequency via Wi-Fi. Python, Yeelight, K-Means, PyQt5, OpenCV libraries must be installed on the system via PIP Install Packages or via executable file, as stated earlier. Mobile application needs Android 4.4 iOS 8.0 for the products setup.

#### **Hardware:**

There are several hardware required for AMP to work properly. Our program is designed to work optimized with Xiaomi Yeelight 1s YLDP13YL. Since the working principles are the same, it is also compatible with Xiaomi Yeelight M2-E27 YLDP26YL and Xiaomi Yeelight W3 YLDP005. The socket for the bulbs should be E27, which is the standard socket type. Bulbholders should work between 100-240V. Bulbs must be able to operate over IEEE 802.11 s/g/n.

#### **Software:**

In order for the program to be compiled, there must be a compiler that supports Python. The system has been tested on Visual Studio and Python IDEs. We assume compiler for necessary language is exists.

## Requirement Specification

## Interface Requirements

#### User Interfaces

The user interface language of our application will be English. It will be simple and easily understandable by users. In our application, there will be the part where the video will be played, the part where the functional keys will be found and a hidden part. Press the key to open the hidden section and the advanced settings tab will appear here. From the advanced settings tab, it will be possible to find, save, activate and test the lamps options. The user will be able to make changes on the video and hardware through this interface.

#### Hardware Interfaces

The following table shows the hardware we use in our system. Explanations and visualizations have also been added.

<table><tbody><tr><td><strong>Figure</strong></td><td><strong>Name</strong></td><td><strong>Definition &amp; Usage Purpose</strong></td></tr><tr><td><p>&nbsp;</p><figure class="image"><img src="https://user-images.githubusercontent.com/93338158/145458963-1f2931d3-7cc9-414b-939a-06d214e8c89d.jpg"></figure></td><td>Xiaomi Yeelight Smart Led Bulb 1s YLDP13YL</td><td>Smart light bulbs are LED light bulbs controllable using a smartphone, tablet, or smart home automation system. The bulbs will be used by AMP to reflect color codes coming through the network.</td></tr><tr><td><p>&nbsp;</p><figure class="image"><img src="https://user-images.githubusercontent.com/93338158/145459248-df39202b-abf8-40e5-b041-f2100c5ce4dd.jpg"></figure></td><td>E27 Bulb Holder</td><td>E27 is the most common type of Edison Screw base, It is often referred to as just ES. The number ’27’ refers to the diameter. This type of base is also compatible with Compact Fluorescent Globes and LED globes. E27 is a 240 Volt bulb as is a standard Bayonet B22.&nbsp;We will use it to power our light bulb.</td></tr><tr><td><p>&nbsp;</p><figure class="image"><img src="https://user-images.githubusercontent.com/93338158/145459266-0820cb04-c112-49fc-bd7d-e3ddec85ffd0.jpg"></figure></td><td>Linux Based Computer</td><td>A computer is an electronic device that manipulates information, or data. We will use the AMP software to process and send the data on the CPU.</td></tr></tbody></table>

### Software Interfaces

We will develop our project as a product. We use Python 3.7.0 when preparing and running the AMP software. While developing the software, we develop it through Visual Studio and Python IDLE. For interface design, we aim to use the PyCharm IDE's Qt Designer tool. Uploading the necessary libraries to the system will be provided by PIP. Since this application is open source, it can be developed/modified during the project.

### Communication Interfaces

There is only one method that we used while communicating between our AMP and bulbs.

### Wi-Fi

Using this technique, we inform bulbs when there is an data flow about color codes.

## Detailed Description of Functional Requirements

In this part of the SRS, we stated functional requirements of the project.

### Use Case Diagram

![UseCaseDiagram](https://github.com/sunshinelif/srs-pictures/blob/main/newuse.jpg)

### Use Cases

In below table, all use cases are explained briefly. Detailed explanation is given as subsections for each use case.  

<table><tbody><tr><th><strong>Use Case Title</strong></th><td><strong>Description</strong></td></tr><tr><th>Select Video</th><td>The video to be played is selected by the User.</td></tr><tr><th>Import Video</th><td>The selected video is added to the system for playback by AMP.</td></tr><tr><th>Discover Bulbs</th><td>The user assigns the AMP to find the smart bulbs in his/her environment.</td></tr><tr><th>Find &amp; Activate Bulbs on Network</th><td>AMP automatically finds the available smart bulbs in the network, saves them to the system and activates them.</td></tr><tr><th>Test Bulbs</th><td>The user tests the&nbsp;bulbs available in the system.</td></tr><tr><th>Play/Pause Video</th><td>Video can be started, paused and stopped by the user.</td></tr><tr><th>Split screen frames, decode and send</th><td>The colors of the video on the screen are decoded by AMP and transferred to the&nbsp;bulbs.</td></tr><tr><th>Ambient Lightning</th><td>The environment is illuminated according to the video colors.</td></tr><tr><th>Display Video</th><td>The video plays on the screen &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</td></tr></tbody></table>

### Scenario 1: Select Video

<table><tbody><tr><th>Use Case Number</th><td>1 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</td></tr><tr><th>Use Case Name</th><td>Select Video</td></tr><tr><th>Summary</th><td>The video to be played is selected by the User.</td></tr><tr><th>Actor</th><td>User, AMP</td></tr><tr><th>Precondition</th><td><ul><li>AMP must be running on the operating system.</li><li>K-Lite Codec Pack must be installed on the operating system.</li><li>The file must be in video format.</li></ul></td></tr><tr><th>Scenario</th><td><ol><li>The user starts the program.</li><li>Selects the video you want to play from the drop-down menu and activates the upload button.</li></ol></td></tr><tr><th>Exceptional Situations &amp; Alternative Flows</th><td><ol><li>Application may not&nbsp;work.<ul><li>Restart the application.</li></ul></li></ol><p>&nbsp;</p></td></tr><tr><th>Postcondition</th><td>1. AMP takes the video in its import queue.</td></tr></tbody></table>

### Scenario 2: Import Video

<table><tbody><tr><th>Use Case Number</th><td>2 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</td></tr><tr><th>Use Case Name</th><td>Import Video</td></tr><tr><th>Summary</th><td>The selected video is added to the system for playback by AMP.</td></tr><tr><th>Actor</th><td>User, AMP</td></tr><tr><th>Trigger</th><td>Video is selected by user</td></tr><tr><th>Precondition</th><td><ul><li>AMP must be running on the operating system.</li><li>The video must have been selected by the user.</li><li>The video must be in a supportable format.</li></ul></td></tr><tr><th>Scenario</th><td><ol><li>The video selected by the user is queued.</li><li>If the selected video is in the correct format, it will be added to the video player inside the AMP software.</li></ol></td></tr><tr><th>Exceptional Situations &amp; Alternative Flows</th><td><ol><li>Video may not open.<ul><li>Upload a video in the correct format</li></ul></li></ol></td></tr><tr><th>Postcondition</th><td>1. AMP makes the video ready for playback and displays it on the screen.</td></tr></tbody></table>

### Scenario 3: Discover Bulbs

<table><tbody><tr><th>Use Case Number</th><td>3 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</td></tr><tr><th>Use Case Name</th><td>Discover Bulbs</td></tr><tr><th>Summary</th><td>The user assigns the AMP to find the smart bulbs in his/her environment.</td></tr><tr><th>Actor</th><td>User, AMP</td></tr><tr><th>Trigger</th><td>The user directs the AMP to find&nbsp;bulbs on the network.</td></tr><tr><th>Precondition</th><td><ul><li>Smart bulbs must be identified on the network.</li><li>Bulbs must be connected to electricity and Wi-Fi.</li></ul></td></tr><tr><th>Scenario</th><td><ol><li>The user activates the Discover Bulbs button.</li><li>The AMP detects&nbsp;bulbs on the network via the Yeelight API.</li><li>The bulbs found on the network are registered in the program.</li></ol></td></tr><tr><th><p>Exceptional Situations &amp;</p><p>Alternative Flows</p></th><td><ol><li>No light bulbs may be found on the network.<ul><li>Wi-Fi connection should be checked.</li><li>It should be checked whether the devices are defined in the network.</li><li>Network connection can be refreshed.</li></ul></li></ol></td></tr><tr><th>Postcondition</th><td>1. Light bulbs in the network will be found by AMP.</td></tr></tbody></table>

### Scenario 4: Find & Activate Bulbs on Network

<table><tbody><tr><th>Use Case Number</th><td>4 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</td></tr><tr><th>Use Case Name</th><td>Find &amp; Activate Bulbs on Network</td></tr><tr><th>Summary</th><td>AMP automatically finds the available smart bulbs in the network, saves them to the system and activates them.</td></tr><tr><th>Actor</th><td>AMP</td></tr><tr><th>Trigger</th><td>The Discover Bulbs button is activated by the user.</td></tr><tr><th>Precondition</th><td><ul><li>Smart bulbs must be identified on the network.</li><li>Bulbs must be connected to electricity and Wi-Fi.</li><li>The operating system must be connected to the network.</li></ul></td></tr><tr><th>Scenario</th><td><ol><li>When the button is activated, Xiaomi devices on the network are found via Yeelight API, smart bulbs are listed.</li><li>The listed bulbs are registered to the system in a certain order.</li><li>The bulbs whose registration process is completed become active.</li></ol></td></tr><tr><th><p>Exceptional Situations &amp;</p><p>Alternative Flows</p></th><td><ol><li>No light bulbs may be found on the network.<ul><li>Wi-Fi connection should be checked.</li><li>It should be checked whether the devices are defined in the network.</li><li>Network connection can be refreshed.</li></ul></li></ol></td></tr><tr><th>Postcondition</th><td>1. Light bulbs in the network are registered in the program and activated. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</td></tr></tbody></table>

### Scenario 5: Test Bulbs

<table><tbody><tr><th>Use Case Number</th><td>5&nbsp;</td></tr><tr><th>Use Case Name</th><td>Test Bulbs</td></tr><tr><th>Summary</th><td>The user tests the&nbsp;bulbs available in the system.</td></tr><tr><th>Actor</th><td>User, AMP, Smart Bulbs</td></tr><tr><th>Trigger</th><td>The Test Bulbs button has been activated.</td></tr><tr><th>Precondition</th><td><ul><li>Bulbs must be defined and saved in the program.</li><li>Bulbs should be on.</li><li>Bulbs must be connected to Wi-Fi.</li></ul></td></tr><tr><th>Scenario</th><td><ol><li>The user activates the Test Bulbs button.</li><li>Cycle values that were previously prepared and embedded in the system are sent to the&nbsp;bulbs by the AMP. &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</li><li>The bulbs reflect the color codes they receive.</li></ol></td></tr><tr><th>Exceptional Situations &amp; Alternative Flows</th><td><ol><li>Bulbs may not reflect color codes.<ul><li>It is checked whether the&nbsp;bulbs are defined and active. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</li></ul></li></ol></td></tr><tr><th>Postcondition</th><td>1. The bulbs reflect the color cycle sent.</td></tr></tbody></table>

### Scenario 6: Play/Pause Video

<table><tbody><tr><th>Use Case Number</th><td>6</td></tr><tr><th>Use Case Name</th><td>Play/Pause Video</td></tr><tr><th>Summary</th><td>Video can be started, paused and stopped by the user.</td></tr><tr><th>Actor</th><td>User, AMP, Screen, Smart Bulbs</td></tr><tr><th>Trigger</th><td>The functional buttons of the AMP are activated.</td></tr><tr><th>Precondition</th><td><ul><li>The video must be selected.</li><li>Bulbs must be identified.</li><li>Light bulbs and Wi-Fi connections must be active.</li></ul></td></tr><tr><th>Scenario</th><td><ol><li>The selected video starts playing by the user.</li><li>The selected video can be paused by the user.</li><li>The selected video can be stopped by the user.</li></ol></td></tr><tr><th>Exceptional Situations &amp; Alternative Flows</th><td><ol><li>The video may not start playing.<ul><li>It should be checked that the file in the correct format is selected. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</li></ul></li></ol></td></tr><tr><th>Postcondition</th><td>1. The video starts playing on the screen.</td></tr></tbody></table>

### Scenario 7: Split screen frames, decode and send

<table><tbody><tr><th>Use Case Number</th><td>7</td></tr><tr><th>Use Case Name</th><td>Split screen frames, decode and send</td></tr><tr><th>Summary</th><td>The colors of the video on the screen are decoded by AMP and transferred to the&nbsp;bulbs.</td></tr><tr><th>Actor</th><td>AMP, Smart Bulbs, Screen</td></tr><tr><th>Trigger</th><td>The video has started playing.</td></tr><tr><th>Precondition</th><td><ul><li>The video must be selected.</li><li>Bulbs must be identified.</li><li>Light bulbs and Wi-Fi connections must be active.</li></ul></td></tr><tr><th>Scenario</th><td><ol><li>The video playing on the screen is decoded by AMP in the background.</li><li>The screen is divided into equal parts as much as the number of&nbsp;bulbs and the weighted colors are listed. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</li><li>The codes of the listed colors are sent to the&nbsp;bulbs.</li></ol></td></tr><tr><th><p>Exceptional Situations &amp;</p><p>Alternative Flows</p></th><td><ol><li>Color codes may not go to bulbs.<ul><li>It is checked whether the&nbsp;bulbs are defined and active.</li></ul></li></ol></td></tr><tr><th>Postcondition</th><td>1. The bulbs receive the color codes of the video that appears on the screen.</td></tr></tbody></table>

### Scenario 8: Ambient Lightning

<table><tbody><tr><th>Use Case Number</th><td>8</td></tr><tr><th>Use Case Name</th><td>Ambient Lightning</td></tr><tr><th>Summary</th><td>The environment is illuminated according to the video colors.</td></tr><tr><th>Actor</th><td>AMP, Smart Bulbs, Screen</td></tr><tr><th>Trigger</th><td>Decoding and sending the color codes to the&nbsp;bulbs while the video is playing</td></tr><tr><th>Precondition</th><td><ul><li>The video must be selected.</li><li>Bulbs must be identified.</li><li>Light bulbs and Wi-Fi connections must be active.</li><li>Video must be playing.</li></ul></td></tr><tr><th>Scenario</th><td>1. The bulbs analyze the codes that come to them and emit the right color led light.</td></tr><tr><th><p>Exceptional Situations &amp;</p><p>Alternative Flows</p></th><td><ol><li>Bulbs may not reflect color codes.<ul><li>It is checked whether the&nbsp;bulbs are defined and active.</li></ul></li></ol></td></tr><tr><th>Postcondition</th><td><ol><li>The bulbs illuminate the environment simultaneously with the image on the screen in line with the color codes they receive. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</li></ol></td></tr></tbody></table>

### Scenario 9: Display Video

<table><tbody><tr><th>Use Case Number</th><td>9</td></tr><tr><th>Use Case Name</th><td>Display Video</td></tr><tr><th>Summary</th><td>The video plays on the screen</td></tr><tr><th>Actor</th><td>User, AMP, Screen</td></tr><tr><th>Trigger</th><td>The video starts playing by the user.</td></tr><tr><th>Precondition</th><td><ul><li>The video must be uploaded to the system by the user.</li></ul></td></tr><tr><th>Scenario</th><td>1. When the user presses the play button, the video starts playing.</td></tr><tr><th><p>Exceptional Situations &amp;</p><p>Alternative Flows</p></th><td><ol><li>The video may not start playing.<ul><li>It should be checked that the correct format video is selected. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</li></ul></li></ol></td></tr><tr><th>Postcondition</th><td>1. The video starts playing on the screen.</td></tr></tbody></table>

## Non-Functional Requirements

In this part of the report, we stated non-functional requirements of the project.

### Performance Requirements

<table><tbody><tr><th><strong>Performance Requirements</strong></th><td><strong>Description</strong></td></tr><tr><th>Response Time</th><td>From the moment the video starts, there should be a delay of at most 1 second between the bulbs reflecting the colors. 1 second is a suitable time as there will be the phases of instantly buffering the screen, decoding the codes, sending it to the&nbsp;bulbs and finally getting a reaction from the &nbsp;bulbs. More than that will cause visual disturbance.</td></tr><tr><th>Error Handling</th><td>In case of an unexpected error, the software manufacturer should be contacted. Software support should be provided on an ongoing basis.</td></tr><tr><th>Scalability</th><td>AMP is controlled by the user through the operating system. The program will run stably unless an extra video is uploaded by the user while the program is running. This situation is blocked by the system.</td></tr><tr><th>Application requirements</th><td>The operating system where the program will run must have 100MB of free space. CPU speed or RAM of device is not a crucial concern.</td></tr></tbody></table>

### Safety Requirements

<table><tbody><tr><th><strong>Safety Requirements</strong></th><td><strong>Description</strong></td></tr><tr><th>Installation Error</th><td>A properly working operating system must be present for installation.</td></tr><tr><th>Compilation Error</th><td>Compilation errors should be reported to the system.</td></tr><tr><th>Error Feedback</th><td>Error feedbacks should be reported to the developers through the system.</td></tr><tr><th>Network Protection</th><td>The network should be protected with an up-to-date password and there should be no leaks. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</td></tr></tbody></table>

### Security Requirements

<table><tbody><tr><th><strong>Security Requirements</strong></th><td><strong>Description</strong></td></tr><tr><th>Wi-fi Connection</th><td>The data on the AMP is regularly transferred to the bulbs via Wi-Fi. The Wi-Fi password must be protected to prevent leaks. The network password for the light bulb and computer must be set by the user and kept up to date.</td></tr><tr><th>Application Protection</th><td>Network and device information on the application is protected so that it cannot be exported. In case of any leakage, the user is responsible for what will happen.</td></tr></tbody></table>

### Software Quality Attributes

<table><tbody><tr><th><strong>Software Quality Attributes</strong></th><td><strong>Definition</strong></td></tr><tr><th>Reliability</th><td>Under normal conditions, the program should run stably.</td></tr><tr><th>Portability</th><td><p>AMP software should work on Linux and</p><p>Windows.</p></td></tr><tr><th>Correctness</th><td>The system should transmit color codes at a uniform rate and without delay.</td></tr><tr><th>Learnability</th><td><p>System shall be easy to understand and simple</p><p>to use for ordinary customers.</p></td></tr><tr><th>Maintainability</th><td>In case of any error, the system should compile itself and reach the solution.</td></tr><tr><th>Extensibility</th><td>The system should be in an expandable state with new functions to be added..</td></tr><tr><th>Testability</th><td>The system should work without errors and all cases where an error may occur should be testable. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</td></tr><tr><th>Efficiency</th><td>The system should be able to run smoothly in relation to the CPU and Wi-Fi connection quality.</td></tr><tr><th>Usability</th><td>The product should be easily usable and discoverable by users.</td></tr><tr><th>Administrability</th><td>The connection information of the bulbs should also be entered into the system manually.</td></tr></tbody></table>

# References

\[1\] Choudhury, A. (2021, May 29). 8 Python GUI Frameworks For Developers. Analytics India Magazine. Retrieved November 10, 2021, from https://analyticsindiamag.com/8-python-gui-frameworks-for-developers/ 

\[2\] Topcoder Opencv Library. (2021, April 2). Topcode. Retrieved November 10, 2021, from https://www.topcoder.com/thrive/articles/what-is-the-opencv-library-and-why-do-we-need-to-know-about-it 

\[3\] YeeLight library. (2020, June 17). Yeelight. Retrieved November 2, 2021, from https://yeelight.readthedocs.io/en/latest/ 

\[4\] Yeelight Smart LED Light Panels \[Preorder\]. (2021, December 9). Yeelight Shop. Retrieved December 9, 2021, from https://us.yeelight.com/shop/yeelight-smart-led-light-panels/ 

\[5\] Need An Extra Hand? Maybe Smart Light Bulbs In Your Home Can Help. (2021, September 16). Lifewire. Retrieved December 9, 2021, from https://www.lifewire.com/smart-light-bulbs-4149561 

\[6\] Edison Light Globes Pty Ltd. (2019, November 18). What is an E27 Lamp holder? •. Retrieved December 9, 2021, from https://edisonlightglobes.com/Shop/ufaqs/what-is-an-e27-lamp-holder/?ph=3b6aeddee4ef1be3abbba355 

\[7\] Computer Basics: What is a Computer? (n.d.). GCFGlobal.Org. Retrieved December 10, 2021, from https://edu.gcfglobal.org/en/computerbasics/what-is-a-computer/1/