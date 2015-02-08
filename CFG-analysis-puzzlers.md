# Interesting codes for AutoRefactor to "fix" or analyze correctly
* [Try-finally clauses defined and demonstrated](http://www.javaworld.com/article/2077609/core-java/try-finally-clauses-defined-and-demonstrated.html)
* [Spartan programming - SendAnEmail case study](http://ssdl-wiki.cs.technion.ac.il/wiki/index.php/SendAnEmail_case_study)
* [The Unpuzzling Kotlin: Bringing Clarity to Your Code](https://www.parleys.com/talk/the-unpuzzling-kotlin-bringing-clarity-your-code) by Svetlana Isakova and Aleksei Sedunov
* [Java puzzlers, Traps, Pitfalls, and Corner Cases](http://www.javapuzzlers.com) ny Joshua Bloch and Neal Gafter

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