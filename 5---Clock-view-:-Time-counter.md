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

## Listener and callback

The time counter feature for the Clock class comes with an implementation for **TimeCounterListener** that offers two methods that describe the time counter state depending on user manipulation.

Time counter state is described in the **TimeCounterState** enumeration. 

```java
public enum TimeCounterState {
    running, paused, stopped
}
```

```java
public class MainActivity extends AppCompatActivity implements TimeCounterListener {
  
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
   
        Clock timeCounter = findViewById(R.id.time_counter);
        timeCounter.setTimeCounterListener(this);
    }

    @Override
    public void onTimeCounterCompleted() {
        Log.i(TAG, "Time counter completed");
    }

    @Override
    public void onTimeCounterStateChanged(TimeCounterState timeCounterState) {
        Log.i(TAG, "Time counter state = " + timeCounterState.name());   
    }

}
```

## Attributes

As defined in the analogical, numeric pr stopwatch section, attributes to customize more the **time counter** type are offered by the library and could be set by either XML or Java implementations.

```xml
<com.arbelkilani.clock.Clock
    android:id="@+id/time_counter"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:numbers_color="@color/red"
    app:clock_type="time_counter"/>
```
```java
Clock timeCounter = findViewById(R.id.time_counter);
timeCounter.setStopwatchTypeFace(R.font.hunters);

// or using StopwatchThemeBuilder class

StopwatchTheme stopwatchTheme = new StopwatchTheme.StopwatchThemeBuilder()
           .setColor(R.color.dark_blue)
           .setFont(R.font.hunters)
           .build();
stopwatch.setStopwatchTheme(stopwatchTheme);
```

A list of attributes are offered (hope to add new mores in the few coming updates) enables developers to customize their own gadget. 

### 1. The color : 
The developer can change the color of the numbers. 
   * **numbers_color** : set the color of the numbers, default value _Color.BLACK_.

Example 1 | Example 2 
:---:|:---: 
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/color/1.png) |

