# Assignment 2: Animated Movie, 2020
## Due Friday 16 th October, 11:55pm (week 13)

## Introduction
For this assignment you will create a short animated movie. The assignment will assess your understanding of 3D programming and animation.

## Task Outline
This assignment consists of five tasks. All students must complete tasks 1, 2 and 3; all students will also complete *either* task 4 or task 5. Task 4 is intended for students who are more technically minded, while task 5 is for more creative students.

> **Note**  
> There will be no additional marks for completing both of tasks 4 and 5.

### Task 1: Animated Movie 50%
This task is to create a short animated movie, which should should contain approximately 30 seconds of animation.

> **Note**  
> Extended periods with little animation will not count towards the 30 seconds. If you need periods like this for dramatic effect, extend the overall length of the movie.

The specific requirements for the movie are as follows:

* 30 seconds of animation that tells a story.
    * Not just random animation.
* Must include one or more sweep objects.
    * At least one sweep object must meet the same requirements as Task 1 in Assignment 1.
        * Sweep objects can be reused from Assignment 1 if desired.
* Must include one or more *animated* composites.
    * At least one composite must meet the same requirements as Task 2 in Assignment 1, with the addition of individually animated components.
        * Composites can be reused from Assignment 1 if desired.

### Task 2: Textured Object 15%

For this task you will create a textured object. It does not need to be included in the movie, but it must be clearly indicated to the marker if this is the case. It should also be easy for the marker to run a scene that includes the textured object.

> **Note**  
> You may use any image for the texture, or create the image yourself.

The specific requirements are:
* The object must consist of more that six polygons that are not coplanar.
    * i.e. must be more complex than a cube.
* Texture coordinates may not be calculated by any of the **calcUV\*** methods that are currently implemented in the Mesh class, or any trivial derivatives of these methods.
    * The coordinates may be calculated procedurally using an alternative method, or by setting them manually.
* The texture must contain recognisable details.
    * Not just a plain colour, noise, or a repeating pattern.

### Task 3: Shader 10%
For this task you will create a new shader. The shader should be based on your *Phong* pixel shader
from the [*Lighting and Shaders*](Tutorials#Lighting-and-Shaders) tutorial, and should be modified to produce a simple cel-shading effect.

To achieve this, you will apply the following pseudocode:
```
colour = result of phong illumination
i = 0.21 * colour.r + 0.72 * colour.g + 0.07 * colour.b
qi = i rounded to the nearest value of {0, 0.1, 0.3, 0.7, 1.0}
celcolour = colour / i * qi
```

### Task 4: Programming Extension 25%
For this task you will complete a significant programming extension. The specifics of your extension must be negotiated with the lecturer.

Some examples of extensions that would be considered *significant* are:
* Development and use of multi-light pixel shaders.
* Shadow implementation.
    * e.g. drop shadows or shadow mapping shaders.
* Other shader-based effect.
* Mesh deformation.
    * e.g. skinning or mesh animation.
* Animated textures.
* Debugging tools.
* Development tools.
    * e.g. simple terrain editor or mesh loader.

> **Note**  
> It is strongly recommended that you discuss your proposed extension with your tutor and or the unit coordinator to ensure that the extension will be achievable and meet requirements.

### Task 5: Extended Movie 25%
To be assessed for this task, your movie must contain 60 seconds of animation.  
It must also meet the following *additional* requirements:
* Must include at least one additional *animated* composite.
    * The composite must meet the same requirements as Task 5 in Assignment 1, with the addition of individually animated components.
        * Composites can be reused from Assignment 1 if desired.
* Must include a sound track.

> **Note**  
> The aesthetic qualities of the extended movie will be judged to a much higher standard than task 1.

## Application Setup
Your application should be setup to run the movie immediately. Any additional components that need to be assessed should be included in an additional application class with clear comments in the Main method showing how to run this application (and comments explaining what additional items are included in this application for assessment – e.g. textured object, programming extension).

Do not neglect the camera setup. The default camera settings are not likely to be the best for your scene. In particular, choose a near clip plane as far from the camera as possible.

> **Important**  
> Disable the *KeyboardController*.  
> This is a movie, not an interactive animation.

Please stop all animation (including camera movement) at the end of your movie, and preferably do something to clearly indicate that the movie has completed (e.g. credits).

## Submission Process
Please follow the submission process below very carefully, it is your responsibility to ensure that the correct files (and only the correct files) are submitted in working order.  
The marker will have very limited time to correct any errors. If the project cannot be made to run correctly in a reasonable amount of time, your assignment will not be marked.

1. Delete any unused files from the resources folder.
2. Double check that the project still runs as expected (and that the correct application is instantiated).
3. In Visual Studio, select **Clean Solution** from the build menu.
    * This is to avoid uploading object files and to ensure a clean build when the marker runs your program.
4. Triple check that the project still runs as expected.
5. Choose **Clean Solution** from the build menu again. **Do not run your program again after this stage!**
6. Quit Visual Studio and zip your assignment folder.
7. Submit the zip via MyLO.
8. After submitting, unzip your submission to a new location and quadruple check that it works.

## Assignment Individuality
You are encouraged to use relevant code from the T3D framework, lectures or tutorials, as the starting point for any new classes that you create, but must clearly acknowledge the origin of such code (in the comments). Similarly, if you find code-snippets or other helpful information online, this also needs to be acknowledged in the comments.

However, this is an individual assignment, which should otherwise be your own individual work. It is expected that you will work with and get (limited) help from other students, but may not use any part of their code or the code of previous students in your solution.

## Marking
### Synopsis of the task and its context

The assignment is worth 25% of the unit mark, and marked out of 100.

**All testing of code will be done using Visual Studio on Windows.**

Your code will be tested both by running what you submit and by viewing your code. Your code may also be run using separate test code.

|Unit learning outcomes| |
|---|:---:|
|On successful completion of this unit, you will be able to:|Task criteria|
|1. Apply programming paradigms for storing and displaying graphical images efficiently|All|
|2. Manipulate graphics data using mathematics techniques|All|
|3. Apply lighting and shading techniques to achieve simple effects|2, 3|

## Criteria
![Criteria](Images/ass2_criteria.png "Criteria")