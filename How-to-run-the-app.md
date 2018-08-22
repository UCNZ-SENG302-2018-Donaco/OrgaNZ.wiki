To run the app:

1. Place [libTUIO.jar](https://eng-git.canterbury.ac.nz/seng302-2018/team-700/blob/master/lib/libTUIO.jar) and [tuiofx-all-0.10.4.jar](https://eng-git.canterbury.ac.nz/seng302-2018/team-700/blob/development/lib/tuiofx-all-0.10.4.jar) into a directory alongside `organz-client-{version}.jar`.

1. Open a terminal in the directory.
2. Enter the command appropriate for your operating system: 
 *  Windows: `java -cp "organz-client-{version}.jar;libTUIO.jar;tuiofx-all-0.10.4.jar" com.humanharvest.organz.AppUI`
 * Linux/OSX: `java -cp "organz-client-{version}.jar:libTUIO.jar:tuiofx-all-0.10.4.jar" com.humanharvest.organz.AppUI`

The login details are provided at [Admin information for app](Admin information for app) for admins and clinicians. Clients can log in without a password (just by selecting one from a list).