## Chapter 4 - Default Methods - The times are others!

### 1 - Understanding the new type of methods
A new type of method come with java 8, its name is _default_ and this type was very used to build the structure inside for a lot of the new functionalities from the language. Now any interface can have methods with body, in other words, **we are be able to write the implementation code inside a method who belongs to an interface**, to enable this new behavior, we just need use the word _default_ in the method assignment. 

To show the use of the new type, we can find the _forEach_ method that is declared inside a _java.lang.Iterable_ interface. But how? If we are using it with the lists! Easy to figure out, the _Iterable_ interface is the mother of the _Collection_ interface, and the Collection interface is the mother of the _List_ interface. Lets take a look in this implementation.
```java
default void forEach(Consumer<? super T> action) {
    Objects.requireNonNull(action);
    for (T t : this) {
        action.accept(t);
    }
}

```
