Integrates Intellij IDEA with Simple Build Tool (SBT) to build Scala projects easily and quickly.

The plugin works with the 0.7.x and 0.10.x series of SBT.

It is recommended to use this in combination with ```sbt-idea``` ([0.7.x](https://github.com/mpeltonen/sbt-idea))
([0.10.x](https://github.com/mpeltonen/sbt-idea/tree/sbt-0.10)) to synchronize the IDEA module structure with
the SBT build.

## Basic Settings

Configure the location of the SBT Launcher and the VM Parameters under ```Settings -> SBT```. (This is only visible after you load a project.)

[[images/sbt-settings.png]]

## Interactive SBT Console

You can use SBT interactively, including running watched command like ```~compile```. Currently there is no tab completion or console history. You can use the built in history commands of SBT, such as ```!!``` to run the last command.

[[images/interactive-console.png]]

## Per Project Configuration

You can use a different SBT Launcher JAR for a project. This is useful if you are migrating projects from SBT 0.7.7 to SBT 0.10.x.

[[images/sbt-settings-per-project.png]]

## SBT_HOME Path Variable

If you check the .idea folder into source control, it is recommended to use a Path Variable to avoid a system dependendent path from being saved.

Configure this under ```Settings -> Path Variable```

Note: On Windows this doesn't work, see: https://github.com/orfjackal/idea-sbt-plugin/issues/44

[[images/sbt-home-path-variable.png]]

Notice that ```.idea/compiler.xml``` contains ```$SBT_HOME```, rather than the hard coded path.

[[images/sbt-settings-persisted.png]]

## Run Configuration Settings

You can replace the built in Make from IntelliJ with SBT by adding a "Before Launch" action to Run Configurations.
It is useful to do this for the Default Run Configuration.

For example, here we set the default Specs2 Run Configuration to build with SBT. (The SBT 0.10 command ```products``` runs ```compile``` and ```copy-resources```.

[[images/set-default-specs2-before-launch-dropdown.png]]

## Notification of Build Failure

The SBT Console will pop up showing hyperlinked errors if the compile fails during a "Before Launch" build.

[[images/build-failure-notification-and-link.png]]

## Run in Current Module

If this option is selected, the build is run in the active module for the Run Configuration. This can avoid needless recompilation modules unrelated to the class that you are running.

[[images/run-in-current-module.png]]

