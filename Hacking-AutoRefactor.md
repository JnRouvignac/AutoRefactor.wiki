Before starting hacking on AutoRefactor, you must setup your environment and download the source code.
To submit pull requests, you must have a github account, so start by creating one.

# Setup Eclipse

1. [Download Eclipse](https://www.eclipse.org/downloads/packages/) and install it
1. Install the [Plugin Development Environment (PDE)](https://www.eclipse.org/pde/) into your Eclipse installation:
  1. `Help` menu > `Install New Software...`
  1. In the opening window: `Work with:` select: `The Eclipse Project Updates - http://download.eclipse.org/eclipse/updates/4.5`
    1. Then down below unfold `Eclipse Plugin Development Tools`
    1. and select `Eclipse PDE Plug-in Developer Resources 3.11.1.v20150904-0345` and `Eclipse Plug-in Development Environment 3.11.1.v20150904-0345`
  1. Then click the `Next >`, `Next >` buttons and then `Finish`
  1. Then restart Eclipse once asked to

# Get the source code
1. Fork the project on github

## git clone the source code
1. `Window` menu > `Perspective` > `Open Perspective` > `Other...`
  1. Select `Git` in the dialog and click `OK` button
  1. Then select `Clone a git repository`
  1. In the opening dialog window;
    1. Enter the location URI (Copy it from your fork on Github)
    1. Then in `Authentication` enter the `User` and `Password` and click `Store in Secure Store`
    1. Then click `Next >` button, and `Next >` button again
    1. Make a note of the `Destination` `Directory`, and click the `Finish` button

## Create Eclipse projects
1. Open a command line prompt
  1. Go to the destination directory of the git clone
  1. then run `mvn clean install`
  1. then run `mvn eclipse:eclipse`
1. Go back to Eclipse
  1. In the `Package Explorer` view, right-click, then select `Import...`
  1. Then in the opening dialog, select `General` > `Existing Projects into Workspace`
  1. Then click `Next >` button
  1. Then click `Browse` button and select the directory where you cloned the git repository





1. In the `Package Explorer` view, right-click, then select `Import...`
1. Then in the opening dialog, select `Maven` > `Existing Maven Projects`
1. Then click `Next >` button
1. Then click `Browse` button and select the directory where you cloned the git repository
1. Then unselect `/pom.`




You can run tests by:
* Running ```mvn clean install```
* Or running JUnit tests directly from Eclipse
