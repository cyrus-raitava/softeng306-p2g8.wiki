## Prototype Testing
As much of this week consisted of learning Unity for the first time, our team opted for a simpler approach to unit testing than the built in framework Unity provides. Given the relatively small scope of the prototype, we felt most comfortable testing manually, either by printing values to the console or playing the scene in Unity, and using Unity’s built-in C# compiler to identify compile-time errors. We are confident that the prototype works as expected, other than those known bugs that we identified during testing. This section presents examples of how we approached testing, which is broken down into unit testing and [playtesting](https://github.com/liamtbrand/softeng306-p2g8/wiki/Play-Testing).

## Unit Testing

### NPC
The NPC system was first tested in isolation before linking up the communication between the other modules such as the game manager and the hiring UIs. This was done by calling relevant methods such as AddNPCToScene and GetRandomNPC with hardcoded values to ensure they worked as expected. 

### Projects
The testing of the project system was also done in isolation, which each step of completing a project tested before implementing the next step. Evidence of testing can be seen in the code and assets, with testing code included in the ProjectManager to test timing, and scenario objects in the TestProjectScenario folder for testing random pop up of scenarios during a project.

### Hiring
The integration of the applicant hiring view and applicant selection from the gridview was done separately from the actual scenes used in the prototype. Because the applicant view relies heavily on data exchanged between the two views it was important that this functionality was tested during development. Dummy data was used to observe the transfer of state from one panel to the other. Several bugs including that of incorrect data parsing as well as unbound components were caught this way.

### Android
Testing was performed on various Android devices (which is our target platform) to ensure that the game renders correctly on different screen sizes and resolutions.

### Level Manager
Through manual testing of the LevelManager, a bug was found in the method that constructed an array of possible character positions in any given level. This was tested by adding characters to the scene via the hiring screen and watching where they appeared. Characters were not placed at desks as expected and were instead placed in a single diagonal line in the scene. After locating an error in the method’s logic, this bug was fixed. Extensive manual testing of this method was subsequently carried out to ensure it behaved as expected.
