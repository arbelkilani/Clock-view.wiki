A **stopwatch** is a handheld timepiece designed to measure the amount of time that elapses between its activation and deactivation.

Using **Clock** class developers can call for all stopwatch features by setting the clock type either using XML or Java implementation. 

```xml
<com.arbelkilani.clock.Clock
   android:id="@+id/clock"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   app:clock_type="stopwatch" />
```
```java
Clock clock = findViewById(R.id.clock);
clock.setStyle(ClockType.ClockType.stopwatch);
```

### 1. Methods

***

In order to interact with the **Stopwatch**, a list of methods are implemented within the Clock class that enables developers to : 

_* Run the stopwatch_

To run the stopwatch, developers should call for the **runStopwatch** method. 
By calling this method the stopwatch will start counting for a lap of time desired. 

```java
clock.runStopwatch();
```

_* Pause the stopwatch_
The stopwatch could be paused at a specific value, depending on user click that calls for pauseStopwach method.

```java
clock.pauseStopwatch();
```

