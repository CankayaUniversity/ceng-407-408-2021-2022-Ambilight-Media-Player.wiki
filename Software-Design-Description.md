# Software Design Description (SRS)

## Table of Contents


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
            <td>
                <table>
                    <tbody>
                        <tr>
                            <td>
                                <strong>TERM</strong>
                            </td>
                            <td>
                                <strong>DEFINITION</strong>
                            </td>
                        </tr>
                        <tr>
                            <td>
                                Ambilight
                            </td>
                            <td>
                                The TV&apos;s edges have lamps that light up the wall in the same colors as the screen. This makes the screen appear larger while also making watching TV in the dark less straining on the eyes.
                            </td>
                        </tr>
                        <tr>
                            <td>
                                UML Diagram
                            </td>
                            <td>
                                It is a modeling language that is used in software engineering to visualize the structure of a system.
                            </td>
                        </tr>
                        <tr>
                            <td>
                                SDD
                            </td>
                            <td>
                                It is the document that explains the software project&apos;s design.
                            </td>
                        </tr>
                        <tr>
                            <td>
                                Python
                            </td>
                            <td>
                                Python is a computer programming language often used to build websites and software, automate tasks, and conduct data analysis.
                            </td>
                        </tr>
                        <tr>
                            <td>
                                Yeelight / API
                            </td>
                            <td>
                                Yeelight Smart LED Bulb is an affordable color LED bulb that user can control. Yeelight Python library is a small library that lets user control bulbs over Wi-Fi.
                            </td>
                        </tr>
                        <tr>
                            <td>
                                K-Means
                            </td>
                            <td>
                                K-means is an Iterative algorithm that divides a group datasets into subgroups based on the similarity and their mean distance from the centroid of that particular subgroup.
                            </td>
                        </tr>
                        <tr>
                            <td>
                                Scrum
                            </td>
                            <td>
                                Scrum is a software engineering application development method.
                            </td>
                        </tr>
                        <tr>
                            <td>
                                Sprint
                            </td>
                            <td>
                                A sprint is a timed period during which a scrum team works to complete a specific amount of work.
                            </td>
                        </tr>
                        <tr>
                            <td>
                                Management of Risk
                            </td>
                            <td>
                                During the construction phase of a project, it is a way of classifying, evaluating, and managing dangers to the project.
                                &nbsp;
                            </td>
                        </tr>
                    </tbody>
                </table>
            </td>
            <td><br></td>
        </tr>
        <tr>
            <td><br></td>
            <td>
                <br>
            </td>
        </tr>
    </tbody>
</table>

## Overview of the Document

*   The SDD is divided into partitions, and the contents of each partition are listed below. Part 2 is the architectural design section, which describes the diagrams that comprise the system and architectural design of the project stages, displays design features, and explains the diagrams that comprise the system's exceptions and conditions. The schemas of the usage scenarios and the contents of the schemas in the SRS document are presented in the third part. The technical aspects of scenario environmental design, the construction stages of that design, and how objects are manufactured and deployed when utilized in environmental design are all covered in part 4. The document's references are listed in part 5.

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

## Class Diagram
Figure-2 below shows the class diagram of AMP. <br>

![Class Diagram](https://github.com/utkuy-ceng/srs-pictures/blob/main/ALPlayerv0.3.jpg)

## Sequence Diagram

# User Interface Design
In this section, we'll describe our designs for various use cases and what features each UI screen includes.
## Main Menu
Figure-3 below shows the main menu of AMP. <br><br>
![Main Menu](https://github.com/utkuy-ceng/srs-pictures/blob/main/MediaPlayerFirstTry.png)
<br>
In order to run any feature of AMP, the user must first select a video. For this reason, a video that is already in the system should be selected by using the open video button. When one of these options is selected, a video will appear on the screen to be played.

## Video-Play Menu
