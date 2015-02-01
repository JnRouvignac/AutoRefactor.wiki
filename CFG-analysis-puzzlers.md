# Interesting codes for AutoRefactor to "fix" 
* [Try-finally clauses defined and demonstrated](http://www.javaworld.com/article/2077609/core-java/try-finally-clauses-defined-and-demonstrated.html)
* [Spartan programming - SendAnEmail case study](http://ssdl-wiki.cs.technion.ac.il/wiki/index.php/SendAnEmail_case_study)

# Code samples
## Infinite loop 1
```java
while  (true) {
    try {
        break;
    } finally {
        continue;
    }
}
```
## Only one iteration
```java
while  (true) {
    try {
        System.exit(0);
    } finally {
        continue;
    }
}
```
## Infinite loop 2
```java
for (byte b = Byte.MIN_VALUE; b <= MAX_VALUE; b++) {
    // infinite loop
}
```

##
http://ssdl-wiki.cs.technion.ac.il/wiki/index.php/SendAnEmail_case_study