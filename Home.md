# Implementing Python inside Unity
## Introduction
Python is a popular programming language created by Guido van Rossum and released in 1991 (Python, 2021). Python is used for things like system scripting which helps creating experiences like making an AI program that you can talk to and turning your MIDI soundboard into a game controller (Kaaij, Joey van der Kaaij Github Profile, 2025). 

The ability of system scripting helped with my personal interest of creating unique experiences for users across the world. When choosing a TTT I saw the topic of embedding languages together and I went immediately to work with seeing if it was possible if Python could be embedded inside Unity and C#. 
I investigated if any other projects already exist which has been made in Unity with Python implemented into it. Sadly, beside some repositories showing off Python in Unity (which I will use to investigate implementing Python into Unity). There seemed to be no project clearly talking about how it has been made by Unity with Python being implemented. 

However, a game has been made that is something like what I like to achieve using the Godot Engine that mixes C# with GDScript. GDScript is Godot’s native scripting which is similar to Python (CoolModderJaydonX, 2025). This project is called KinitoPET (troy_en, 2025). A psychological horror experience where an entity appears on your screen who acts like a 2000s virtual assistant. This experience makes use of your laptop by for example opening apps like camera and paint and paints on the paint app. I like to recreate this experience in my own games which is why I like to implement Python into Unity.
### Evaluation proposal
 I want to implement and call Python scripts and methods into Unity's C# scripts. Evaluating the performance by testing Python exclusive libraries in Unity with different parameters and comparing the execution times.
## Implementing Python into Unity and C#
Implementing Python inside Unity and C# was harder than expected. Unity stopped supporting the “Python for Unity” package since the release of Unity 6.1 (UnityChinny, 2024). I still wanted to see if it was possible to implement python afterwards in my own way, so I looked at a lot of different approaches. I tried to look into repositories like Unity3D-Python-Editor (cesardeazevedo, 2017) and Unity-PythonNet (shiena, 2025). 

This left me with 2 different C# packages to implement Python inside C#. PythonNet and IronPython. I eventually chose PythonNet. While IronPython is a full implementation of Python inside of C# (Gallardo, 2025). It is limited with using custom packages and libraries compared to PythonNet (Gallardo, 2025). PythonNet is a bridge between C# and Python which allows you to use all the custom packages and libraries that Python has to offer (Gallardo, 2025). Which is in line with my evaluation proposal. This was my biggest decision maker for choosing the package.

Implementing PythonNet into Unity has been an incredibly tough experience, since I had to reset the project a few times following some failed tries using the Unity-PythonNet repository. I did eventually find a tutorial on Reddit which managed to show me a proper way to implement Python into Unity (vrgenerated, 2021). From there I investigated how to implement my own custom code and get, set and call variables, methods and functions. 

The biggest problems I got is how Python gets detected by Unity. If any libraries are added it must be in a specific library folder inside the embedded python folder even if the custom project inside the library folder already contains said library. The second problem is that if you make any changes to your scripts inside of your project. Unity will not properly detect it unless you restart Unity. I could not figure out how to fix it as of writing this. However, this issue is not that big of an issue for the prototype, so I moved on after spending some time experimenting and testing. I did make an extra dropdown menu next to File and Edit which contains a button that reimports the Python folders. This sadly only fixes any issues related to Unity not detecting new Pythons libraries right away.
## Implementing the tests
This prototype has 4 different sections you can use that does something with the Python code in some way. 2 of them are just fun things you can play or generate with and the other 2 are purely to test the speeds. 

The tests parameters are set in the input field during runtime. These values are parsed into ints which will then be used for the actual tests. The setup like parsing has not been considered when doing these tests. The execution time shown is only for what the tests are meant for (for example, the generate image test only times how long the function is busy creating the image. Not parsing the values for example). Fetching the python function is part of the test and the time is considered with the execution time since I consider it part of testing Python embedding and how Python reacts to us calling doing these tests.

All tests done are recorded in CSV files which are linked with this document (for more information about CSV files and saving data, see “Saving the data”). Each test has been executed 10 times, and the execution time has been written down. The average execution time has then been calculated by hand using a calculator for fact checking. 
The following sections are as follows:
### Russian Roulette Minigame
This test has mostly been implemented to test if Python is properly implemented and if Unity and C# can access it. This test uses the shutdown pc/laptop code that I made earlier which uses the Python OS package. This code comes from when I was making a Discord bot for one of my Personal Portfolio Subjects (Kaaij, DiscordBot, 2025). I turned it into a Russian Roulette game. When you click the button, your chances are 1 in 6 of shutting down your laptop. The random number, check and shutdown code are all done in Python. C# handles the Unity Button press and calling the Python Method.

With that being said. THIS DOES WORK! SAVE YOUR DOCUMENTS AND OTHER APPLICATIONS BEFORE TRYING IT OUT!! 

Since this code shuts down your laptop. I decided to not implement a data recorder/logger due to the code possibly breaking due to the shutdown code.


