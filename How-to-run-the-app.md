To run the app:

1. Place [libTUIO.jar](https://eng-git.canterbury.ac.nz/seng302-2018/team-700/blob/master/lib/libTUIO.jar) and [tuiofx-all-0.10.4.jar](https://eng-git.canterbury.ac.nz/seng302-2018/team-700/blob/master/lib/tuiofx-all-0.10.4.jar) into a directory alongside `organz-client-0.5.jar`.

1. Open a terminal in the directory.
2. Enter the command appropriate for your operating system: 
 *  Windows: `java -cp "organz-client-0.5.jar;libTUIO.jar;tuiofx-all-0.10.4.jar" com.humanharvest.organz.AppUI`
 * Linux/OSX: `java -cp "organz-client-0.5.jar:libTUIO.jar:tuiofx-all-0.10.4.jar" com.humanharvest.organz.AppUI`
4. *(Optional)* The app will run by default in desktop mode. To run it in multi-touch mode, add an additional argument `--ui=touch` on the end of the command.
5. *(Optional)* The app will by default connect to our docker server hosted at `http://csse-s302g7.canterbury.ac.nz:8080/`. To instead connect to a server hosted on the local machine, add an additional argument `--host=http://localhost:8080` on the end of the command.

The login details are provided at [Admin information for app](Admin information for app) for admins and clinicians. Clients can log in without a password (just by selecting one from a list).