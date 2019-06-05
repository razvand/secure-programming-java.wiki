# Files

Files are the interface for applications to interact with the outside world. Files may contain malicious information or may be the entry point to malicious applications. This results in data leak or resource consumption or denial of access.

Files are not part of the application, so they are outside of the application's control. The application must ensure proper behavior, irrespective of the outside world.

## Concepts

files, types of files

symbolic links, secure directories

file naming, file attributes, file permissions

time-of-check time-of-use (TOCTOU) attacks

operating with files in Java

## Tasks

### Link

Enter the `05-files/link/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, "exploit" it the fix it.

Based on [FIO00](https://wiki.sei.cmu.edu/confluence/display/java/FIO00-J.+Do+not+operate+on+files+in+shared+directories)

### Zip Bomb

Enter the `05-files/zip-bomb/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, "exploit" it the fix it.

Based on [IDS04](https://wiki.sei.cmu.edu/confluence/display/java/IDS04-J.+Safely+extract+files+from+ZipInputStream)

Uses zip bomb from [here](https://unforgettable.dk).

### Naming

Enter the `05-files/naming/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, "exploit" it the fix it.

Based on [IDS50](https://wiki.sei.cmu.edu/confluence/display/java/IDS50-J.+Use+conservative+file+naming+conventions)

### Toctou

Enter the `05-files/toctou/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, "exploit" it the fix it.

Based on [FIO51](https://wiki.sei.cmu.edu/confluence/display/java/FIO51-J.+Identify+files+using+multiple+file+attributes)

### Temporary Files

Enter the `05-files/temp-file/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, "exploit" it the fix it.

Based on [FIO03](https://wiki.sei.cmu.edu/confluence/display/java/FIO03-J.+Remove+temporary+files+before+termination)

### End of File

Enter the `05-files/eof/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, "exploit" it the fix it.

Based on [FIO08](https://wiki.sei.cmu.edu/confluence/display/java/FIO08-J.+Distinguish+between+characters+or+bytes+read+from+a+stream+and+-1)

### Path Selection

Enter the `05-files/path-selection/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, "exploit" it the fix it.

Based on [FIO16](https://wiki.sei.cmu.edu/confluence/display/java/FIO16-J.+Canonicalize+path+names+before+validating+them)
