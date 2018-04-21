## Chapter 3 - Functional Interfaces - One method! 

### 1 - Java funcional interfaces examples
Like said before, the Java compiler only can execute lambda commands in functional interfaces. **Functional interfaces are interfaces where exist just one abstract method**. It's important say that all interface methods are public and abstract by default.
To elucidate this explanation, I have created a main class named "Chapter3", and in the first lines can be saw examples using two very commons internal java interfaces:

The first one is the 'Runnable', that used with threads and its implementation before Java 8 was like below.
```java
Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println("running now...");
    }
};
new Thread(r).start();
``` 
Then I turned the syntax code to use lambda.
```java
Runnable r1 = () -> {
    System.out.println("running now...");
};
new Thread(r1).start();
``` 
And to finish the 'Running' example, I left the code with a single line, keeping the code cleaner. 
```java
new Thread(() -> System.out.println("running now...")).start();
``` 

The second one chose, was the old swing java button and its action when clicked it. As usual, the start code was wrote using the before Java 8 way.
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

### 2 - My owner funcional interfaces