## Singleton whith lazy iniatilization and thread-safe
```java
public class Singleton { 
  private Singleton() {}

  private static class Contenitore { 
    private final static Singleton INSTANCE = new Singleton();
  }

  public static Singleton getInstance() {
    return Contenitore.INSTANCE;
  }
}
```
## Singleton using Enum

```java
public enum SimpleSingleton {
    INSTANCE;
    public void doSomething() {
    }
}
 
//Call the method from Singleton:
SimpleSingleton.INSTANCE.doSomething();
```