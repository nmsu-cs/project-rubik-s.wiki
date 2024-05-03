# Project Overview
The objective of this project was to develop a graphical-user-interface (GUI) that will guide the user through the steps to solve a Pocket Cube (referred to as "cube"), a 2x2x2 Rubik's cube. To user will have the option of inputting a cube through a second GUI and can then press the solve button for the next step in the solving process. 

At the start, the user will be given an already solved cube. Since the GUI functions as an emulator, it allows the user to implement the regular movements of a Rubik's cube; each face is capable of turning clockwise or counterclockwise. 

<img width="773" alt="CubeHome" src="https://github.com/nmsu-cs/project-rubik-s/assets/123344120/98036729-ea1a-4369-bfa5-c581e01a9a0c">

There is a menu at the top that has three functions:

- Set Cube

- Save Cube

- Import Cube





Set Cube will create a pop-up that allows the user to set the colors of each square on the cube. 

<img width="483" alt="SetCube" src="https://github.com/nmsu-cs/project-rubik-s/assets/123344120/163a0f7f-befd-4aec-bdda-728f893d0e84">

Save cube will save the current configuration of the cube into a comma-separated-values (CSV) file. 

<img width="301" alt="SaveCube" src="https://github.com/nmsu-cs/project-rubik-s/assets/123344120/3701454d-d5c5-46e3-bc1b-13f5b9e9a445">

Import cube will open a file dialog to the folder where the previously exported cubes are.
 
<img width="636" alt="ImportCube" src="https://github.com/nmsu-cs/project-rubik-s/assets/123344120/8f418e93-d919-454e-bce2-e4be27406a24">


Once the user is ready to solve the cube, they can click the solve button and be given the next step to solve the Rubik's cube. There is also an option to shuffle the cube, which will execute 20 pseudorandom movements on the cube. 

<img width="477" alt="NextStep" src="https://github.com/nmsu-cs/project-rubik-s/assets/123344120/eef3a3c8-ccfb-46ac-a5d1-4dd3c7d95c28">

# End User Profile
The software will be targeted towards multiple users sharing the same overall goal: to solve a Rubik's cube. 

However, recognizing that the goals between several users may differ slightly, the program will adjust to providing different solutions to different end users. Each described below.

**End User 1 - The Average User**

The intent was for the program to have multiple algorithms for providing the next step to solving the Rubik's cube. The average person to utilize this app will be someone who simply aims to solve a Rubik's cube and will therefor choose the faster algorithm. However, due to time constraints on time, this feature was expunged from the assignment.


**End User 2 - The Learning User**

The first algorithm was intended be the known simple, recognizable, and memorizable, method of solving the Rubik's cube. This was mostly for users who want to easily memorize how to solve the cube. However, as previously stated, this feature was removed.

**End User 3 - The Competitive User**

The second algorithm will be the faster way of solving the cube. This algorithm will be mostly for users who want to learn the fast way of solving the Rubik's cube to compete for a faster solve time.

**End User 4 - Emulator**

The program has buttons that will emulate the movements on a 2x2x2 cube. This feature may be utilized for experimenting or simply playing with a digital version of a Rubik's cube.

# Value Proposition

The value this project brings to the user is the ability to solve a Rubik's cube in the fastest way possible. The traditional methods used to solve Rubik's cubes use identifiable patterns and use memorizable algorithms to alter the cube. Usually these take dozens of movements. In reality, every 2x2x2 Rubik's cube can be solved in 14 movements.

# Product Core

The core of the product is its ability to identify the shortest possible path to solve the input cube while using a friendly emulator. 
