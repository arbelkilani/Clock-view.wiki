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

Example 1 | Example 2 | Example 3
:---:|:---: |:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/3.png)|

## Methods

In order to interact with the **Stopwatch**, a list of methods are implemented within the Clock class that enables developers to : 

### 1. Running the stopwatch : 

To run the stopwatch, developers should call for the **runStopwatch** method. 
By calling this method the stopwatch will start counting for a lap of time desired. 

```java
clock.runStopwatch();
```

### 2. Pausing the stopwatch : 

The stopwatch could be paused at a specific value, depending on the user click that calls for pauseStopwach method.

```java
clock.pauseStopwatch();
```

### 3. Stopping the stopwatch : 

Also, the user has the possibility to stop the stopwatch and **reset** values to its initial state. 

```java
clock.stopStopWatch();
```

### 4. Saving value : 

Stopwatch clock type has the possibility to save at the click moment to save the current value.

```java
clock.saveStopwatch();
```

In order to retrieve a saved value, the developer has to implement the **StopwatchListener** listener which offers the callback **onStopwatchSaveValue** which contains an object instance of **StopwatchSavedItem**. 

```java
public class MainActivity extends AppCompatActivity implements StopwatchListener {
  
  @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
   
        Clock clock = findViewById(R.id.clock);
        clock.setStopwatchListener(this);
  }

  @Override
    public void onStopwatchSaveValue(StopwatchSavedItem stopwatchSavedItem) {
        Log.i(TAG, "Saved value = " + stopwatchSavedItem.toString());
  }

}
```

By implementing the **StopwatchListener** listener, a second method **onStopwatchStateChanged** will be implemented inside your code which returns the **current state** of the stopwatch depending on the related methods called. 

All the state are listed in an enumeration called **StopwatchState** : 

```java
public enum StopwatchState {
    running, paused, stopped
}
```

```java
@Override
public void onStopwatchStateChanged(StopwatchState stopwatchState) {
   Log.i(TAG, "Stopwatch state = " + stopwatchState.name());   
}
```

## Attributes

As defined in the analogical section, attributes to customize more the **numeric** clock type are offered by the library and could be set by either XML or Java implementations.

```xml
<com.arbelkilani.clock.Clock
    android:id="@+id/stopwatch"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:numbers_color="@color/red"
    app:stopwatch_font="@font/hunters"
    app:clock_type="stopwatch"/>
```
```java
Clock stopwatch = findViewById(R.id.stopwatch);
stopwatch.setStopwatchTypeFace(R.font.hunters);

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

### 1. The font : 
Numbers font could also be modified and changed by using @font resources.
   * **stopwatch_font** : change the default font , default value _R.font.proxima_nova_regular_.

Example 1 | Example 2 
:---:|:---: 
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/font/1.png) |


