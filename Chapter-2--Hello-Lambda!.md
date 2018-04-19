## Chapter 2 - Hello Hello lambda - here is from the earth! 

### 1 - Creating entities 

First of all, I have created a new entity named 'Player' with three attributes: name, number and captain, to represent a soccer player in the real world. The @Data and @AllArgsConstructor annotations is part of lombok project, that is used to easier build an entity, with this we don't need write the boiler plate code (getters/setters/constructors/toString/equalsAndHashCode). 
```java
@Data
@AllArgsConstructor
public class Player {

	private String name;
	private int number;
	private boolean captain;

	public void printName() {
		System.out.println("The player name is: " + name);
	}

```  
Then I have created another new entity named 'Team' to join players and return then in two ways: a mutable team where we can modify players and a immutable team where it cannot change the players.
```java
public class Team {

	private List<Player> players;

	public static Team getImmutableTeam() {
		Player p1 = new Player("Marcelo Grohe", 1, false);
		Player p3 = new Player("Pedro Geromel", 3, true);
		Player p4 = new Player("Walter Kanneman", 4, false);
		return new Team(Arrays.asList(p1, p3, p4));
	}

	public static Team getMutableTeam() {
		Player p29 = new Player("Arthur", 29, false);
		Player p7 = new Player("Luan", 7, true);
		Player p11 = new Player("Everton", 11, false);
		List<Player> players = new ArrayList<>();
		players.add(p29);
		players.add(p7);
		players.add(p11);
		return new Team(players);
	}
```
### 1 - Using loops on the old way and the new way starting with the lambda concepts. 

After to give life from the entities, I have created an main class named 'Chapter2' to ilustrate the first concepts inside lambda using java. 
The first steps after instantiate a new team.
```java
Team team = Team.getImmutableTeam();
```
Then, the next step was to show how the loop was made before the java 8, of course, we have another ways to do this functionality, but for me the explanation way is the easiest.
```java
for (Player p : team.getPlayers()) {
    p.printName();
}
``` 
So, in this moment, we really start a java 8 concepts, and the start was made using the new List method called 'forEach' 
# to be continued ...
