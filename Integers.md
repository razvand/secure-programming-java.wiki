# Integers

Integers are the fundamental data type in programming languages. Although aparently simple and harmless, improper integer handling cand lead to vulnerabilities. Issues such as integer overflows, casts, truncations, are causes of severe issues in modern applications.

In this chapter we look into integer handling in Java, common pitfalls and ways to mitigate them.

## Concepts

integer representation: size, signature, 2's complement

basic integer data types in java

integer overflow, integer casts

arbitrary precision integers

floating point

## Tasks

### Print

Similar idea with [NUM03](https://wiki.sei.cmu.edu/confluence/display/java/NUM03-J.+Use+integer+types+that+can+fully+represent+the+possible+range+of++unsigned+data).

### Conversion

Similar idea with [NUM12](https://wiki.sei.cmu.edu/confluence/display/java/NUM12-J.+Ensure+conversions+of+numeric+types+to+narrower+types+do+not+result+in+lost+or+misinterpreted+data).

### Overflow

### Safe Operations

Based on [NUM00](https://wiki.sei.cmu.edu/confluence/display/java/NUM00-J.+Detect+or+prevent+integer+overflow).

### Big Integers

### C Issue

Follow instrutions [here](http://koala.cs.pub.ro/training/wiki/secure-low-level-programming/capitole/07-intregi#smash-the-stack-wargame-level-7).

### Floating Point

### Big Decimal

Based on [NUM10](https://wiki.sei.cmu.edu/confluence/display/java/NUM10-J.+Do+not+construct+BigDecimal+objects+from+floating-point+literals) and [NUM11](https://wiki.sei.cmu.edu/confluence/display/java/NUM11-J.+Do+not+compare+or+inspect+the+string+representation+of+floating-point+values).

### Integer-Floating Point Conversions

Based on [NUM13](https://wiki.sei.cmu.edu/confluence/display/java/NUM13-J.+Avoid+loss+of+precision+when+converting+primitive+integers+to+floating-point) and [NUM50](https://wiki.sei.cmu.edu/confluence/display/java/NUM50-J.+Convert+integers+to+floating+point+for+floating-point+operations).