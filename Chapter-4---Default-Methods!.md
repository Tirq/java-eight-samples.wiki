## Chapter 4 - Default Methods - The times are others!

### 1 - Understanding the new type of methods
A new type of method comes with Java 8, its name is _default_ and this type was very used to build the structure inside for a lot of the new functionalities from the language. Now any interface can have methods with a body, in other words, **we are able to write the implementation code inside a method who belongs to an interface**, to enable this new behavior, we just need to use the word _default_ in the method assignment. 

To show the use of the new type, we can find the _forEach_ method that is declared inside a _java.lang.Iterable_ interface. But how? If we are using it with the lists! Easy to figure out, the _Iterable_ interface is the mother of the _Collection_ interface, and the Collection interface is the mother of the _List_ interface. Let's take a look at its implementation.
```java
default void forEach(Consumer<? super T> action) {
    Objects.requireNonNull(action);
    for (T t : this) {
        action.accept(t);
    }
}

```
### 2 - The Consumer and its methods
As we have seen previously, the _forEach_ method receives a _Consumer_. The _Consumer_ is a _Functional Interface_ because have just one abstract method, but it can have another default methods, and to show this situation, below follows the _Consumer_ interface.
```java
@FunctionalInterface
public interface Consumer<T> {
    void accept(T t);
    default Consumer<T> andThen(Consumer<? super T> after) {
        Objects.requireNonNull(after);
        return (T t) -> { accept(t); after.accept(t); };
    }
}
```
We can note that the _Consumer_ interface has the optional annotation _@FuncionalInterface_, also the _accept_ method is doing the paper of the **single abstract method**, and finally the _andThen_ method is one of many **default methods** who an interface can have. The last method responsibility is to execute some logic in the sequence, give us the power of composing different scenarios with pieces of reusable codes.

After to understand the _default methods_, I decided to create the main class named _Chapter4_, and in the first line, I have created a new team, but different in the _Chapter2_ team, this one has a mutable team and soon you will understand why.  
```java
Team team = Team.getMutableTeam();
```
Then, I gave life to a new scenario where the name player is printed before, and in the sequence, its number is shown, using the newest method created at _Player_ class, but it is so simple, who does not worth explain it. 
```java
Consumer<Player> printName = p -> p.printName();
Consumer<Player> printNumber = p -> p.printNumber();
team.getPlayers().forEach(printName.andThen(printNumber));
```
The result of the previous code is like bellow for each player who belongs to the team.
```java
The player name is: <name>
The player number is: <number>
```
### 3 - The removeIf default method
A new world of possibilities opened with the arrive of default methods, and one example of this is the new default method created in the _Collection_ interface, its name is _removeIf_ and promise makes easier the task of removing an item in a list, using a predicate to decided if remove or not. Below you will see the next lines of _Chapter4_ class, where I have written some examples of this new method. The first lines create a predicate without using Lambda expression to test if the player number is greater than 11, and finally, the predicate is used in the _removeIf_ default method.
```java
Predicate<Player> predicate = new Predicate<Player>() {
    @Override
    public boolean test(Player t) {
        return t.getNumber() > 11;
    }
};
team.getPlayers().removeIf(predicate);
```
The follows two lines, show how to create a predicate using Lambda expression and reduce lines from the code explained before.
```java
Predicate<Player> predicateLambda = t -> t.getNumber() > 11;
team.getPlayers().removeIf(predicateLambda);
```  
Finally the last example is using the shortest way to write the same operation, just the necessary code. 
```java
team.getPlayers().removeIf(p -> p.getNumber() > 11);
``` 
As I said before, I created a team with mutable players, because the _removeIf_ method use internally the _remove_ method, a known and old method belongs to the List interface, and as you should guess, the _remove_ method thrown an _UnsupportedOperationException_ if you try remove an item from an immutable list, what is tottaly acepted. 

So, do not forget the main purpose of the default methods: **they were added to the Java language evolve interfaces without break the legacy code**. That is all for now. 

