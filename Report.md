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

<img width="938" height="527" alt="image" src="https://github.com/user-attachments/assets/a4a86f21-2b56-48d7-87ea-22ab7d47d966" />

Since this code shuts down your laptop. I decided to not implement a data recorder/logger due to the code possibly breaking due to the shutdown code.

## Image Generator
I created an image with a Gaussian Blur effect to show off what Pythons exclusive packages could bring to Unity while also looking at the speed. Using Pythons Numpy Library, I set up a randomizer that creates random colours all over the image which later gets the Gaussian Blur using the OpenCV library (0x263A, 2021; Coding With Nobody, 2024).
I also stored the execution time along with the image values. That way I can see if creating images like these are viable during runtime and can be properly used for future projects using procedural generation for example. 
 
<img width="940" height="528" alt="image" src="https://github.com/user-attachments/assets/f3517a7e-9cdd-461b-a5a6-ea4122db76f3" />

For the testing I made the image resolution 4096 by 4096 to simulate a high detailed texture and to easily see how the execution time varies over a higher iteration amount. The kernel is set to 5 and the seed that I gave NumPy is 132. The amount of blur iterations is the only value varied since that was the best way to look at the speed while keeping the rest consistent. I stopped after testing 1000 iterations because the execution time would be too long to write down.
 
<img width="878" height="515" alt="image" src="https://github.com/user-attachments/assets/a9d49678-df1f-482c-9d29-f552edcf91dd" />

Overall, I am quite pleased with the result of this experiment. I expected python to take a bit longer per iteration. This not only shows it is somewhat viable to generate (lower resolution) images for procedure or puzzle elements but also how fast the connection is between Unity and Python.
If you run the code and press the “Generate Image” button. You should see the generated image in the root folder of the Unity project.

If you open the image, then you should see the image similarly like this (depending on your settings):

<img width="418" height="418" alt="image" src="https://github.com/user-attachments/assets/adf5e123-4ff3-4797-9eb7-f81de6617b24" />

## Iteration Test
This test is to test out how fast or slow Python is compared to Unity without using any exclusive packages/libraries. Determining how useful the implementation of Python is. I set up a for loop that loops through a set amount of iteration. The number of iterations is customized during runtime by typing in the number in the input field.
 
<img width="820" height="461" alt="image" src="https://github.com/user-attachments/assets/322a5841-5feb-4a7f-b1e9-d3dfc4356c07" />

The test started with the iterations set to 100000 to see a visual difference and ended with 1000000000 because the execution time would be too long for the chart if we did more iterations than that.

<img width="914" height="574" alt="image" src="https://github.com/user-attachments/assets/835bc9e7-cc75-431c-a9ff-afbc6cf9690b" /> 

The execution time per loop increases almost linearly. However, C# is faster in this case. This is because of how C# handles its code compared to Python. C# is converted into bytecode which is something our laptop/pc understands better while Python reads each line of code, then converting said line into bytecode and then runs it. Making C# faster (Tushinsky, 2025).

## Array Sorting Test
This test is done to test out how fast or slow Python is compared to Unity while using the NumPy library. An array gets randomly created in Python using the NumPy library by a fixed seed (which is set during runtime by the input fields). This array then gets send to another Python function or C# method which then gets sorted from 0 to 1. Python uses the NumPy.Sort function and C# uses the [array].Sort() function from System.

<img width="902" height="504" alt="image" src="https://github.com/user-attachments/assets/cc57f0ac-0695-492b-b184-d0ec6265027d" /> 

This test is performed with a fixed seed of 432. Since this test is about sorting the array. I did not include the time it takes to set up a random array through Python. This is why the test might take longer than what the result says. The average execution time gathered is purely from activating the custom method or function that calls the Sort function of the given array. We started with testing from a size of 1000 because that was when we saw a noticeable difference. I then ended the test at 10000000 because the difference would be too big to note down in the chart.
 
<img width="1010" height="651" alt="image" src="https://github.com/user-attachments/assets/e80bf3ea-ecb8-4b22-9d89-ca7943a363df" />

The result of this took me by complete surprise. As we saw in the loop iterations test. C# is clearly faster than Python. Here it is the other way around.

Looking at NumPy, NumPy makes use of Vectorization. Vectorization means the code contains no manual loops or indexing. Those operations still occur, but they run behind the scenes inside optimized, pre-compiled C code. Making it fast (NumPy Developers, 2025). 

This shows that even though Python is overall slower. It does have some libraries or packages that C# does not have which helps in optimizing and creating new experiences that is normally not possible in C# and Unity.

## Saving the data
I created a static class that has a struct with variables that the test could use to fill in the results of the tests. Each struct instance then gets converted into a line in a CSV file to look back on. The reason I chose to use the CSV file format is because Excel is compatible with it. Allowing more people to easily access it with less help. I save the files containing the data inside the appdata folders since that location remains valid and accessible even when playing the build.

The files are named after the tests you do, and the columns are separated by what it stores. The first line of each document shows what kind of information each column contains. Once you have done a test it will either create a now document if there are no documents made about the test you did, or it will append a line of information to the existing document. Keeping the data neatly stored in its proper place.

## Conclusion
Unity makes use of C# which already is enough to create a lot of games and experiences. However, after performing these tests. We can conclude that Python has libraries that are efficient enough to be used to create new mechanics or to optimize the game more than C# possibly can. Making it a great tool for future game creation and this prototype is a great start to create a great tool for the marketplace or to create experiences I did not think was possible.
