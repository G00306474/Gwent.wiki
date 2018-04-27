
# Year 3 Project Gwent
## Kevin Moran G00306474
## Project supervisor: Damien Costello
### [Introduction video](https://youtu.be/9Sp7Ff-nBag)
# 	Introduction
 In this repository you will find a project that I decided to build as a 3rd year project for my module professional practice in IT. I built this project on my own as I was unable to find a partner to work with. I had weekly meetings with my project supervisor Damien Costello. I choose to build a card game called Gwent from the Witcher 3 video game. I choose to build it in c# UWP using visual studios 2017. I was originally intending to use Unity but my supervisor advised against it as there is a steep learning curve for people unfamiliar to the platform. So I choose c# as its a language I was mostly unfamiliar with. With UWP this app can be released to the windows store for the desktop market and the mobile market with relative ease. 
# 	System Requirements
To run this app you must [Visual Studios 2017](https://www.visualstudio.com/) installed(due to the app being unfinished)
For the finished version you would only need a windows device to download the app from the windows store

# 	Technology Used 
## Visual Studio 2017
 Visual Studio .NET is a Microsoft-integrated development environment (IDE) that can be used for developing consoles, graphical user interfaces (GUIs), Windows Forms, Web services and Web applications.
Visual Studio is used to write native code and managed code supported by Microsoft Windows, Windows Mobile, Windows CE, .NET Framework, .NET Compact Framework and Microsoft Silverlight. Visual Studio .NET’s code editor supports IntelliSense and code refactoring, while the Visual Studio .NET integrated debugger supports both source and machine-level debugging. Visual Studio .NET includes other built-in tools, like a form designer, which is useful when building GUI applications; a Web designer that creates dynamic Web pages; a class designer that is used to create custom libraries, and a schema designer for database support.

## Universal Windows Platform (UWP)

 Universal Windows Platform (UWP), which provides a common app platform on every device that runs Windows 10. The UWP provides a guaranteed core API across devices. Adaptive controls and layout panels help you to tailor your UI across a broad range of device screen resolutions and sizes, and respond to multiple kinds of device input. A unified app store makes your app available on Windows 10 devices such as PC, tablet, Xbox, HoloLens devices.
UWP is flexible. You can use languages such as C#, C++, Javascript, and VB.

## C-Sharp(c#)
C# is a general-purpose language designed for developing apps on the Microsoft platform and requires the .NET framework on Windows to work. C# is often thought of as a hybrid that takes the best of C and C++ to create a truly modernized language

# •	Features of the Implementation
The cards are read from a Json file and then stored in an object list, where five cards are randomly slected and then passed into a list named p1Hand and another list named p2Hand. The p1Hand is then passed into a collection list that is then displayed on the screen. 
# •	Limitations
The game does not fully work. 
Also with using uwp there is not much ability for inexperienced coders to design the layout of there app. 
No minmax system for the computer to play cards againt the player
# 	Known Bugs
When the player clicks on there cards there should be an option to play card in one of the boxs above where the cards are displayed.
# 	Recommendations for Future Development

For future development of this app I would like to get the game to a state where I could implement a min max system. So the the player could have a full game against a computer. 

# 	Conclusions
If I was to do this app again I would have done it in Unity as while I was looking for tutorials on UWP there was limited options for inexperienced coders. I also found the Microsoft documentation too in-depth for people inexperienced in working with UWP/C#. I did find however that visual studio is a good platform for coding with and while I had only a short look at visual studio blend it seems pretty robust. The Quick Actions and suggested code often helped me work out the exact syntax I needed. 
# Useful Resources
[C# Documentation](https://docs.microsoft.com/en-us/dotnet/csharp/)
[Windows 10 development for absolute beginners](https://channel9.msdn.com/Series/Windows-10-development-for-absolute-beginners)
[Visual Studio IDE](https://www.visualstudio.com/vs/)
[Sample Apps Built by Microsoft](https://github.com/Microsoft/Windows-universal-samples/tree/master/Samples)



