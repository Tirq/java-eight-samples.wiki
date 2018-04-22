## Chapter 3 - Functional Interfaces - One method! Just it!

### 1 - Java Functional Interfaces examples
Like said before, the Java compiler only can execute lambda commands in Functional Interfaces. **Functional Interfaces are interfaces where exists just one abstract method**. It's important to say that all interface methods are public and abstract by default.
To elucidate this explanation, I have created a main class named _Chapter3_, and in the first lines can be sawed examples using two very commons internal java interfaces:

The first one is the _Runnable_, that used with threads and its implementation before Java 8 was like below.
```java
Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println("running now...");
    }
};
new Thread(r).start();
``` 
Then I turned the syntax code to use lambda expression.
```java
Runnable r1 = () -> {
    System.out.println("running now...");
};
new Thread(r1).start();
``` 
And to finish the _Runnable_ example, I left the code with a single line, keeping the code cleaner. 
```java
new Thread(() -> System.out.println("running now...")).start();
``` 

The second one chose, was the old swing java button and its action when clicked it. As usual, the start code was written using the before Java 8 way.
```java
java.awt.Button btn = new Button();
    btn.addActionListener(new ActionListener() {
        @Override
	public void actionPerformed(ActionEvent e) {
	    System.out.println("Button clicked ...");
	}
    });
``` 
The lambda way was wrote in the next lines. First the verbose and bored code.
```java
btn.addActionListener((e) -> {
    System.out.println("Button clicked ...");
});
``` 
And to finish this example, the loved single line code implementation.
```java
btn.addActionListener(e -> System.out.println("Button clicked ..."));
```  

### 2 - My own Functional Interface
It's very easy to create your own Functional Interface and not to special need be done, the Java compiler has the power to identify a Functional Interface just by its structure. There is an optional Java annotation called _@FunctionalInterface_ who can be used or not. But why optional? Easy to answer, all the older code would change, so the Java team core decided not rewrite the legacy code. A questionable decision for me. 

It's important to say that the _@FunctionalInterface_ annotation does not allow the interface have more than one abstract method. If you do not respect this rule, an exception will be thrown. 
Neither less important if you decided not to use the annotation, that is totally accepted, you cannot use lambda expressions when this interface has more than one abstract method.

So with this knowledge, I wrote my first Functional Interface using its annotation, _Validator_ was the name that I have chosen. The code is showed below. 
```java
@FunctionalInterface
public interface Validator<T> {
    boolean isValid(T t);
}
```
Then I decided to use my newest Functional Interface in the followed lines from the _Chapter3_ main class. I wanted to test if a number is odd. The before Java 8 implementation was the first one. 
```java
Validator<Integer> oddValidator = new Validator<Integer>() {
    @Override
    public boolean isValid(Integer t) {
        return t % 2 != 0;
    }
};
System.out.println("Is 5 odd? " + oddValidator.isValid(5));
``` 
Finally I wrote a lambda expression to get the same result, reaching a more beautiful code or at least easier to read. 
```java
Validator<Integer> oddValidatorLambda = t -> t % 2 != 0;
System.out.println("Is 5 odd? " + oddValidatorLambda.isValid(5));
```
The last two lines are showing that is allowed **read** a local variable inside an expression lambda, but be aware, changes in the value of the variable are forbidden.
```java
String color = "blue";
new Thread(() -> System.out.println("The sky is " + color)).start();   
```
Well I want finish this chapter with a curiosity and a question.
> The Functional Interfaces, was called to SAM types (Single Abstract Method).

Which name do you prefer?

a - Functional Interface

b - SAM types (Single Abstract Method)
