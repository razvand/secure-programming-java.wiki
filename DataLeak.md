# Data Leaking

Improper input validation or bad programming practices may get Java programs to leak sensitive data. This data may be provide what the attacker wants (such as passwords, PIN numbers, photos, account details) or help as part of a great attack. Input validation and proper programming practices, considering all possible outcomes and abusive behaviors of a program, help prevent against information leaking.

We complement the [Input Validation chapter](https://github.com/razvand/secure-programming-java/wiki/InputValidation) with example on how abusive behavior of apparently correct Java programs alllows data leaks.

## Concepts

input, infiltration, exfiltration

program output: standard output, log files, errors

side/covert channel attacks: learning program behavior through indirect means (time to run, errors, resource consumption, electromagnetic waves)

logging and exception handling

hard coding sensitive data

## Tasks

### Logging Unsanitized User Input

Enter the `04-data-leak/logging/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, "exploit" it the fix it.

Based on [IDS03](https://wiki.sei.cmu.edu/confluence/display/java/IDS03-J.+Do+not+log+unsanitized+user+input)

### Exceptions

Enter the `04-data-leak/exceptions/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check both source code files (`Logging.java` and `Sensitive.java`), find the issue with it, "exploit" it then fix it.

Based on [ERR01](https://wiki.sei.cmu.edu/confluence/display/java/ERR01-J.+Do+not+allow+exceptions+to+expose+sensitive+information) and [ERR02](https://wiki.sei.cmu.edu/confluence/display/java/ERR02-J.+Prevent+exceptions+while+logging+data)

### Private Data and Methods

Enter the `04-data-leak/private/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, "exploit" it the fix it.

Based on [SEC00](https://wiki.sei.cmu.edu/confluence/display/java/SEC00-J.+Do+not+allow+privileged+blocks+to+leak+sensitive+information+across+a+trust+boundary) and [OBJ05](https://wiki.sei.cmu.edu/confluence/display/java/OBJ05-J.+Do+not+return+references+to+private+mutable+class+members)

### Hard Coded Information

Enter the `04-data-leak/hard-codibg/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code, find the issue with it, "exploit" it the fix it.

Based on [MSC03](https://wiki.sei.cmu.edu/confluence/display/java/MSC03-J.+Never+hard+code+sensitive+information)
