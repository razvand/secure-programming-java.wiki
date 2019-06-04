# Input Validation

Data sent to a program needs to be validated. If not properly checked, input data may cause illegal or malicious behavior especially if it is intepreted. Interpreted data may be queries (SQL, XML, LDAP), commands, scripts, regular expressions, format strings.

We take a look into ways of abusing/attacking Java programs that do not properly validate their inputs.

## Concepts

program inputs: standard input, sockets, forms, IPC, files, environment

intepreting program inputs

sanitization vs validation (admitting and rejecting input)

injection attacks

denial of service attacks due to malformed input

## Tasks

### SQL Injection

Enter the `03-input-validation/sql-injection/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Think of ways of abusing the program and leak entries in the database. You need to abuse the database query by providing invalid input. Fix the issue.

To be able to run the program you need to download the SQLite JDBC jar file from [here](https://bitbucket.org/xerial/sqlite-jdbc/downloads).

You run the program by using a command such as below

    java -cp .:sqlite-jdbc-3.27.2.1.jar SQLiteJDBC aionescu iej0eixeTail

Based on: [IDS00](https://wiki.sei.cmu.edu/confluence/display/java/IDS00-J.+Prevent+SQL+injection)

**Hint**: You can "abuse" the password argument.

### XML Injection

Enter the `03-input-validation/xml-injection/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Think of ways of abusing the `XMLInjection` program by providing input as shown in the comments. Use the `XMLReader` program to read and parse the XML file. Fix the issue.

Based on: [IDS16](https://wiki.sei.cmu.edu/confluence/display/java/IDS16-J.+Prevent+XML+Injection)

See documentation of XML parsing in Java [here](https://www.mkyong.com/java/how-to-read-xml-file-in-java-dom-parser/).

### XML Bomb

Enter the `03-input-validation/xml-bomb/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). See what happens when you run the `XMLReader` program. Fix the issue by uncommenting the lines at the beginning of the `main()` method.

This is an example of the [Billion laughs attack](https://en.wikipedia.org/wiki/Billion_laughs_attack).

Discussions on prevening the attack are [here](https://stackoverflow.com/questions/26488319/how-to-prevent-xml-injection-like-xml-bomb-and-xxe-attack).

### XML External Entity (XXE)

Enter the `03-input-validation/xxe/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). See what happens when you run the `XMLReader` program. Fix the issue by uncommenting the lines at the beginning of the `main()` method.

See a description of the attack [here](https://gist.github.com/mgeeky/4f726d3b374f0a34267d4f19c9004870).

Discussions on prevening the attack are [here](https://stackoverflow.com/questions/40649152/how-to-prevent-xxe-attack).

### Format String

Enter the `03-input-validation/format/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, leak information that is not otherwise available. Fix the issue.

Based on: [IDS07](https://wiki.sei.cmu.edu/confluence/display/java/IDS07-J.+Sanitize+untrusted+data+passed+to+the+Runtime.exec%28%29+method)

A summary of the `format()` method is [here](https://dzone.com/articles/java-string-format-examples). Check the `Date and Time Formatting` section and the `Argument Index` section.
