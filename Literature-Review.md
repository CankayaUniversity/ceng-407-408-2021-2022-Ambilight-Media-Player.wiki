**Utku Yılmaz**, **Emre Can Aşık**, **Elif Akçayır**, **Ayhan Arıcı**,**Tonguç Berat Özel**

{_c1911406_, _c1811291_, _c1811251_, _c1811252_, _c1711050_}@**student.cankaya.edu.tr**

Department of Computer Engineering, Çankaya University

Oct 31, 2020, **version 1.0**


## Table of Contents

[Table of Contents](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review/#table-of-contents)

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
- [References](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Ambilight-Media-Player/wiki/Literature-Review#3references)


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



# 3)	References<br>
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
[11] DreamScreen HD & 4K - Smart TV Backlighting. (2018, November 21). Kickstarter. Retrieved November 9, 2021, from https://www.kickstarter.com/projects/237916976/dreamscreen-hd-and-4k-led-backlighting-for-any-hdm/description

