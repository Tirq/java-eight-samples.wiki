## Chapter 4 - Default Methods - The times are others!

### 1 - Understanding the new type of methods
A new type of method comes with Java 8, its name is _default_ and this type was very used to build the structure inside for a lot of the new functionalities from the language. Now any interface can have methods with a body, in other words, **we are able to write the implementation code inside a method who belongs to an interface**, to enable this new behavior, we just need to use the word _default_ in the method assignment. 

To show the use of the new type, we can find the _forEach_ method that is declared inside a _java.lang.Iterable_ interface. But how? If we are using it with the lists! Easy to figure out, the _Iterable_ interface is the mother of the _Collection_ interface, and the Collection interface is the mother of the _List_ interface. Let's take a look at this implementation.
```java
default void forEach(Consumer<? super T> action) {
    Objects.requireNonNull(action);
    for (T t : this) {
        action.accept(t);
    }
}

```
### 2 - The Consumer and its default methods
As we have seen previously, the _forEach_ method receives a _Consumer. The _Consumer_ is a _Functional Interface_ because have just one abstract method, but it can have another default methods, and to show this situation, below follows the _Consumer_ interface.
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
We can note that the _Consumer_ interface have the optional annotation _@FuncionalInterface_, also the _accept_ method is doing the paper of the **single abstract method**, and finally the _andThen_ method is one of many **default methods** who an interface can have. The last method responsibility is execute some logic in the sequence, given us the power of compose different scenarios with pieces of reusable codes.

After to understand the _default methods_, I decided to create the main class named _Chapter4_ and give life a new scenario when the name player is printed before and in the sequence, its number is shown.
```java
Team team = Team.getMutableTeam();
		Consumer<Player> printName = p -> p.printName();
		Consumer<Player> printNumber = p -> p.printNumber();
		System.out.println("a - default method andThen...");
		team.getPlayers().forEach(printName.andThen(printNumber));
```

