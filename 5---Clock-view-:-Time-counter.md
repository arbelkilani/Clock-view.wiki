The **Time counter** is a widget that counts down from a specified time interval and used to generate a time delay.

Using **Clock** class developers can call for all **time counter** features by setting the clock type either using XML or Java implementation. 

```xml
<com.arbelkilani.clock.Clock
   android:id="@+id/time_counter"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   app:clock_type="time_counter" />
```
```java
Clock timeCounter = findViewById(R.id.time_counter);
timeCounter.setStyle(ClockType.ClockType.time_counter);
```

Example 1 | Example 2 | Example 3
:---:|:---: |:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/3.png)|

## Methods

In order to interact with the **Time counter**, a list of methods are implemented within the Clock class that enables developers to : 

### 1. Running the time counter : 

To run the time counter, developers should call for the **runTimeCounter** method. 
By calling this method the time counter will start counting down from a value that should be passed to the methods as milliseconds value. 

```java
long value = TimeUnit.HOURS.toMillis(0) +
                TimeUnit.MINUTES.toMillis(2) +
                TimeUnit.SECONDS.toMillis(13);
timeCounter.runTimeCounter(value);
```

### 2. Pausing the time counter : 

The time counter could be paused at a specific value, depending on the user click that calls for pauseTimeCounter method.

```java
clock.pauseTimeCounter();
```

### 3. Stopping the time counter : 

Also, the user has the possibility to stop the time counter and **reset** values and progress to them initial state. 

```java
clock.stopTimeCounter();
```
