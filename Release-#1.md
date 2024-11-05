# Release 1
## Thought Process Behind the Goals Set for Release 1
For our first release, the team decided that the best approach would be to fully form our user interface for the Frontend. We came to this conclusion after we realized that the document given to us by our shareholder was still somewhat volatile as after being given the initial document, there were a couple revisions made in the following weeks. Due to this, we made the decision to deal with what we knew would not change about the project, that being how to display the information provided to us. That being said, we created the documentation necessary for the project in the earlier iterations. Once completed with the documentation, the mockup for the [UI Mockup](https://github.com/XavierGuertin/WildfireVisualizationProject/wiki/UI-Mockups) was created. With this document finalized, we were able to delegate the UI component tasks among various team members.

We were successful in being able to create the UI components necessary for this project. All the components we created are dynamic, so when we create the backend endpoints all we need is to load the data in the frontend which won't create any unnecessary overhead. Our UI is a simple overlay over a world map. Having the application as one page where the user can access everything makes it much easier to navigate. It also puts focus on the important part of the application, that being the map itself. We are able to close these overlay tabs as well, as to not to pollute the user's screen with menus. These are some screenshots of the application as it stands for release 1 (Note the world map is being rendered using OpenLayers, it is not a static image):

***

![image](https://github.com/user-attachments/assets/f7600c5f-8482-4458-a56c-1a33bc4844ed)

***

![image](https://github.com/user-attachments/assets/725ae8ae-7d5e-41f3-aedc-111fd7d743e4)

***
We were also able to get most of our CI/CD pipeline functional. We have two workflows created, one for running tests/linting and another one for containerizing the project into an image that gets sent to Docker Hub. The CI/CD still does have some tweaks that we want to make such as adding code coverage for the backend and such, however seeing as we were not able to start on the backend before this release, this will be taken care of in the next iteration. We do still have static code analysis using SonarCloud which appears in every pull request, but we would like to use SonarQube in the future throughout the CI/CD cycle as it can provide in depth reports on what needs changing.

Ideally we wanted to start on our backend as well by the end of this iteration, however that wasn't feasible as it took our stakeholder until the week of release 1 before he was able to provide a valid data set. As we are dealing with data that contains a huge amount of parameters, we wanted to get an example before we started implementing any actual backend code to ensure when we start writing it, we have the final version of the data in hand. Had we implemented a version of it beforehand, then received the final data and had to go back and modify, it could create some confusion and overhead for the project. So as it stands, we have the boilerplate code setup and are ready to implement our backend endpoints starting in the next iteration.