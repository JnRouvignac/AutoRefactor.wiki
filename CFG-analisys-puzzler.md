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
## only one iteration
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