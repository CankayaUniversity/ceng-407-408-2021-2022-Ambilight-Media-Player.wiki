# Ambilight Media Player Project Report
## Table of Contents

[Literature Review](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review/#table-of-contents)

- [Öz](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#%C3%96z)
- [Abstract](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#abstract)
- [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#introduction)
- [Development Environment](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#1development-environment)
  * [Python](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#apython)
  * [Yeelight API](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#byeelight-api--library)
  * [K-Means](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#ck-means)
  * [PyQt5](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#dpyqt5)
  * [OpenCV](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#eopencv)
  * [Flutter](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#fflutter)


- [Related Works](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#2related-works)
  * [Philips Ambilight](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#aphilips-ambilight)
  * [Lightberry](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#blightberry)
  * [Dream Screen Backlight](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#cdreamscreen-backlight)

[Software Requirement Specification (SRS)](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review/#table-of-contents)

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
		
[Software Design Description (SDD)](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review/#table-of-contents)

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
*   [Conclusion & Discussion](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/CENG-407-Project-Report/_edit#conclusion--discussion)

[References](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Software-Requirement-Specification#references)

# Literature Review
# Öz<br>
Günümüz dünyası her geçen gün daha da modernleşmektedir. Akıllı cihazların hayatımızdaki konumları her geçen gün genişlemektedir. İletişim, temizlik, sağlık, eğlence, finans gibi birçok alanda akıllı cihazlardan faydalanmaktayız. Bu alanlarda ilerlemeler gerçekleştikçe artık evlerimizde de bu ihtiyacı hissetmeye başlamamız kaçınılmaz olmuştur. İnsanlar artık kendileri evde değilken evin temizlenmesini, havasının filtrelenmesini, sahip olduğu ürünlerin tazeliğini kontrol edebilmeyi kendilerince gereksinim olarak görmektedir. İnsanlar sadece bu teknolojiye sahip olmayı değil göze de hitap etmesini istemektedir. Günümüzde çoğunluğu gençler olmak üzere teknolojiye bağlı kalmayı başarabilmiş insanların evlerindeki bilgisayar, kulaklık, aydınlatma sistemleri, televizyon gibi birçok ürünün göze güzel gelmesi önemli bir kriter oluşturmaktadır. Bu ihtiyaçtan yola çıkarak bahsedilen ürünlerin birçoğunda RGB teknolojisi kullanılmaktadır. Bu proje insanların günlük hayatta kullandıkları bilgisayarlarından videolar izlerken ortamın bu videolardaki renkler kullanılarak aydınlatmasını ve bunu dinamik bir şekilde sağlamasını amaçlamaktadır. Kullanıcı ortam aydınlatması sayesinde kendini izlediği filmin, dizinin veya videonun içerisinde hissedebilir. Ortam aydınlatmasını masaüstü uygulaması aracılığı ile kontrol edebilecek ve kendi tercihlerini uygulayabileceği seçimler yapabilecektir.<br>
Bu literatür taraması ile duyulan gereksinime yönelik bir sistemin nasıl tasarlanacağını, karşımıza çıkacak sorunlara çözümler üretebilmeyi, kullanışlı ve fiyat/performans dengesine sahip bir ürün ortaya çıkarabilmek için katmamız gerekenleri öğrenmeyi ve önceki çalışmaların özetini sunmayı hedefliyoruz.
<br>Anahtar Kelimeler: Ortam Aydınlatma, RGB, Masaüstü Uygulama<br>
# Abstract<br>
Today's world is becoming more and more modern every day. The position of smart devices in our lives is constantly expanding. Smart devices are used in many areas such as communication, cleaning, health, entertainment and finance. As progress has been made in these areas, it has become inevitable that this need will begin to be felt in homes. People no longer consider it necessary to clean the house, filter the air, and control the freshness of the products they own when they are not at home. People want not only to have this technology, but also to appeal to the eye. Today, it is an important criterion that many products such as computers, headphones, lighting systems, televisions in the homes of people who have managed to stay connected to technology, mostly young people, are attractive to the eye. Based on this need, RGB technology is used in many of the products mentioned. This project aims to illuminate the environment by using the colors in these videos while watching videos from the computers that people use in their daily life and to provide this dynamically. Thanks to the ambient lighting, the user can feel himself in the movie, series or video being watched. It will be possible to control the ambient lighting through the desktop application and make choices where preferences can be applied. <br>
With this literature review, we aim to learn how to design a system for the needs, to find solutions to the problems we will encounter, to learn what we need to add in order to come up with a product that is useful and has a price / performance balance, and to present a summary of previous studies. <br>Keywords: Ambient Lighting, RGB, Desktop Application<br>

# Introduction<br>
Today, technological products are designed to meet many needs of people. With the emergence of these technological products, desktop or mobile applications have also been developed to control them. Our goal is to enable users to easily reach the environment they want, thanks to the video ambient illuminator. With this application, it can be selected whether the lamps will work or whether they will be colored in sync with the video. In this way, you can have a more realistic and eye-catching experience. Moreover, the screen part of the lamps can be selected via the application and changes can be made via IP addresses. The program running in the background will instantly capture the images on the screen, find the color tones and send instructions to the necessary lamps to reflect these colors. Thanks to this application, you can bring the cinema to your home and eliminate screen borders. You can set your mood for that day by using this technology in your living room, living room or bedroom. For example, you may want to feel yourself on the green field while watching a football match, or you may get lost in the blue while watching the ocean. Some television brands may have similar technology, but computer monitors do not have this feature. It does not make sense to use those technologies in computer monitors in terms of price. While this system works in an embedded way in television products, it will work with open source code in our project. From this point of view, it stands out compared to others in terms of cost and usage. <br>
We will be using the Python Programming Language for our project because this way we can create a Linux/Windows based project. In addition, Yeelight, the lamp we want to use, has its own Python library. The fact that it is more stable and readable compared to other languages has also been effective in this choice. Our team has experience with Python and is in constant communication with each other. Ultimately, we chose this language because the software environment we intend to develop and intermediary programs such as VLC, whose libraries we will use to play the video, interact well with Python.<br>
# 1)	Development Environment<br>

## a)	Python<br>
Python **[1]** is a computer programming language often used to build websites and software, automate tasks, and conduct data analysis. Python is a general purpose language, meaning it can be used to create a variety of different programs and isn’t specialized for any specific problems. This versatility, along with its beginner-friendliness, has made it one of the most-used programming languages today. **[2]** Python on Windows, macOS, and Linux operating systems. Python can help with build management, bug tracking, and testing. Software developers can use Python to automate testing for new products or features. This was one of the reasons of our choice of Python as envoriment.

## b)	Yeelight API / Library<br>
The YeeLight Python library is a small library that lets you control your YeeLight RGB LED bulbs over WiFi. **[3]** Yeelight smart devices allow  users who are willing to play with the device with their own softwares.

## c)	K-Means<br>
Clustering is a collection of methods for dividing data into groups, or clusters. Clusters are roughly described as collections of data objects that are more comparable to each other than to data objects from other clusters. **[4]** Kmeans Algorithm is an Iterative algorithm that divides a group of n datasets into k subgroups /clusters based on the similarity and their mean distance from the centroid of that particular subgroup/ formed. In our project, we will use this python library to find the color intensities in the image we get from the video, and to convert them into a result by clustering. **[5]**

## d)	PyQt5<br>
PyQt is a GUI module that integrates the Qt C++ cross-platform framework to the Python language.  Qt is more than just a graphical user interface toolkit, which is why it includes abstractions for network sockets and threads, as well as Unicode, SQL, databases, SVG, OpenGL, XML, an operational web browser, a service system, and a large number of GUI widgets. **[6]** Also Qt Designer tool can be used to create and develop an interface for Ambilight Media Player.

## e)	OpenCV<br>
OpenCV is a large open-source library for image processing, computer vision, and machine learning. Python, C++, Java, and other programming languages are supported by OpenCV. It can analyze images and videos to recognize objects, faces, and even human handwriting. **[7]** Many organizations, including Google, Amazon, Microsoft, and Toyota, use this library today. A large number of scholars and developers participate. It is simple to install on any operating system, including Windows, Ubuntu, and MacOS.

## f)   Flutter
Flutter is a Google-developed open source user interface platform. It is used to create cross-platform applications from a single codebase for Android, iOS, Linux, Mac, Windows, Google Web Platform, and the web. The Flutter framework is made up of two parts: a software development kit and a widget-based user interface library. Sliders, buttons, and text inputs are among the reusable UI elements in this package. Developers working with the Flutter framework will use the Dart programming language to create mobile apps. **[8]** Dart is a typed object programming language that focuses on front-end development, with a syntax similar to JavaScript.

# 2)	Related Works<br>

## a)	Philips Ambilight<br>
Rows of LED bulbs are integrated into the edges of a Philips Ambilight TV. Ambilight 2, 3, and 4 light up 2, 3, or 4 sides of the screen, correspondingly. The TV's lighting can be set up in a variety of ways. The LED lamps light up in the colors of the screens when the screen mode is selected. In music mode, the lighting changes to match the beat of the music.[9] The company applies this technology only to televisions. You have no choice but to buy the product. Thanks to our application, we will make a similar technology available on TV screens or monitors.

## b)	Lightberry<br>
Lightberry is a plug-and-play RGB LED kit for Raspberry Pi that is simple to use. Everything you'll need (except the Rpi) is included in the box, and it's ready to use without the need for soldering. Lightberry can be used in a variety of ways, but it's most commonly placed behind the TV to create ambient light that adjusts to what's on screen.[10] Lightberry is compatible with any Raspberry Pi video (i.e. MKV files, video streams like youtube). <br>
Lightberry can also be utilized with an external HDMI source (blu-ray player, game console, etc.) however this arrangement requires the purchase of a separate component – ​​an HDMI Converter. The downside of this technology is that you need to have a Raspberry Pi to use it. This is the problem in terms of the overall cost of the product. Even if you have the necessary products, there are stages such as software setup and plugin configuration, and it is observed that it is not a user-friendly system for people who are not very interested in technology. While we are creating our project, we aim to correct these aspects as well.

## c)	DreamScreen Backlight<br>
DreamScreen is a Smart TV Lighting Kit with LEDs that react to what you're seeing on your TV. DreamScreen enlarges your TV, softens the picture, and makes your favorite TV, Video Games, and Movies bigger and better. It adjusts to any size TV and works with any HDMI source. WS2812B, SK6812, and WS2813 digital RGB LED lights are presently supported by DreamScreen DIY.[11] The total number of LEDs is limited to 250. Each side may contain 45 people, with the top and bottom each having 80. Because this is a DoItYourself(DIY) product, the user must purchase the leds separately and perform the installation themselves. Although it is not widely used due to size and LED constraints, it has reached a point where it can be used as a temporary substitute. The high standards and labor redundancy stand out as drawbacks. Since the product is also presented as a kickstarter project, the support team and sales team are weak compared to other product providers.

# Software Requirement Specification (SRS)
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

# Software Design Description (SDD)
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

*   The SDD is divided into partitions, and the contents of each partition are listed below. Part 2 is the systemdesign section, which describes the diagrams that comprise the system and architectural design of the project stages, displays design features, and explains the diagrams that comprise the system's exceptions and conditions. The third part User Interface Design. Part 4 is Use Case Realization. In this section, the block diagram of the system is drawn and briefly explained. The last part is about the Discussion & Conclusion. 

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



# 	References<br>
[1] About Python. (2021, November 9). Python.Org. Retrieved November 1, 2021, from https://www.python.org/about/<br><br>
[2] What Is Python Used For? A Beginner’s Guide. (2021, September 22). Coursera. Retrieved November 1, 2021, from https://www.coursera.org/articles/what-is-python-used-for-a-beginners-guide-to-using-python <br><br>
[3] YeeLight library. (2020, June 17). Yeelight. Retrieved November 2, 2021, from https://yeelight.readthedocs.io/en/latest/ <br><br>
[4] Sharma, P. (2021, April 26). K Means Clustering Simplified in Python. Analytics Vidhya. Retrieved November 9, 2021, from https://www.analyticsvidhya.com/blog/2021/04/k-means-clustering-simplified-in-python/<br><br>
[5] Real Python. (2021, January 8). K-Means Clustering in Python: A Practical Guide. Retrieved November 9, 2021, from https://realpython.com/k-means-clustering-python/<br><br>
[6] Choudhury, A. (2021, May 29). 8 Python GUI Frameworks For Developers. Analytics India Magazine. Retrieved November 10, 2021, from https://analyticsindiamag.com/8-python-gui-frameworks-for-developers/<br><br>
[7] Topcoder Opencv Library. (2021, April 2). Topcode. Retrieved November 10, 2021, from https://www.topcoder.com/thrive/articles/what-is-the-opencv-library-and-why-do-we-need-to-know-about-it<br><br>
[8] What Is the Flutter Framework? (2021, May 18). Perfecto by Perforce. Retrieved December 17, 2021, from https://www.perfecto.io/blog/what-is-flutter-framework<br><br>
[9] Coolblue. (2021, September 21). This is the Philips Ambilight - Coolblue. Retrieved November 7, 2021, from https://www.coolblue.nl/en/advice/philips-ambilight.html#id-what-is-philips-ambilight <br><br>
[10] Lightberry. (2013, January 24). Lightberry. Retrieved November 8, 2021, from http://guide.lightberry.eu/ <br><br>
[11] DreamScreen HD & 4K - Smart TV Backlighting. (2018, November 21). Kickstarter. Retrieved November 9, 2021, from https://www.kickstarter.com/projects/237916976/dreamscreen-hd-and-4k-led-backlighting-for-any-hdm/description <br><br>
[12] Choudhury, A. (2021, May 29). 8 Python GUI Frameworks For Developers. Analytics India Magazine. Retrieved November 10, 2021, from https://analyticsindiamag.com/8-python-gui-frameworks-for-developers/ <br><br>
[13] Topcoder Opencv Library. (2021, April 2). Topcode. Retrieved  November 10, 2021, from https://www.topcoder.com/thrive/articles/what-is-the-opencv-library-and-why-do-we-need-to-know-about-it <br><br>
[14] YeeLight library. (2020, June 17). Yeelight. Retrieved November 2, 2021, from https://yeelight.readthedocs.io/en/latest/ <br><br>
[15] Yeelight Smart LED Light Panels [Preorder]. (2021, December 9). Yeelight Shop. Retrieved December 9, 2021, from https://us.yeelight.com/shop/yeelight-smart-led-light-panels/ <br><br>
[16] Need An Extra Hand? Maybe Smart Light Bulbs In Your Home Can Help. (2021, September 16). Lifewire. Retrieved December 9, 2021, from https://www.lifewire.com/smart-light-bulbs-4149561 <br><br>
[17] Edison Light Globes Pty Ltd. (2019, November 18). What is an E27 Lamp holder? •. Retrieved December 9, 2021, from https://edisonlightglobes.com/Shop/ufaqs/what-is-an-e27-lamp-holder/?ph=3b6aeddee4ef1be3abbba355 <br><br>
[18] Computer Basics: What is a Computer? (n.d.). GCFGlobal.Org. Retrieved December 10, 2021, from https://edu.gcfglobal.org/en/computerbasics/what-is-a-computer/1/ <br><br>

