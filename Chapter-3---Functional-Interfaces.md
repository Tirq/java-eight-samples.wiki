Like said before, the java compiler only can execute lambda commands in functional interface. **Functional interfaces are interfaces where exist just one abstract method**. It's important say that all interface methods are public and abstract by default.
To elucidate this explanation, I have created a main class named "Chapter3", and in the first lines can be saw examples using two commons java interfaces. 
The first one is the 'Runnable', that user joined with threads and its implementation before java 8 was usually like below.
```java
Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println("running now...");
    }
};
new Thread(r).start();
``` 
To turn the previews implementation to lambda the syntax change   
 
```java
Runnable r1 = () -> {
    System.out.println("running now...");
};
new Thread(r1).start();
``` 
And to finish this example, it was showed the same code wrote using a single line, keeping the code cleaner. 
```java
new Thread(() -> System.out.println("running now...")).start();
``` 



```java

``` 
