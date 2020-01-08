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
timeCounter.setClockType(ClockType.time_counter);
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
    app:values_color="@color/red"
    app:clock_type="time_counter"/>
```
```java
Clock timeCounter = findViewById(R.id.time_counter);
timeCounter.setStopwatchTypeFace(R.font.hunters);

// or using StopwatchThemeBuilder class

TimeCounterTheme timeCounterTheme = new TimeCounterTheme.TimeCounterThemeBuilder()
           .setShowProgress(true)
           .setProgressColor(R.font.hunters)
           .build();
timeCounterTheme.setTimeCounterTheme(timeCounterTheme);
```

A list of attributes are offered (hope to add new mores in the few coming updates) enables developers to customize their own gadget. 

### 1. The color : 
The developer can change the color of the numbers. 
   * **values_color** : set the color of the numbers, default value _Color.BLACK_.

Example 1 | Example 2 
:---:|:---: 
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/color/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/color/2.png) |

### 2. The font : 
The developer can change the color of the numbers. 
   * **values_font** : set the font of the numbers, default value _R.font.proxima_nova_regular_.

Example 1 | Example 2 | Example 3
:---:|:---:|:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/font/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/font/2.png) |
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/font/3.png) |

### 3. The border : 
The **time counter** type could handle a border, which could be customized in terms of color and of corners radius value in order to get various themes.

Clock class offers a new enumeration to handle different **border shapes**. 

```java
public enum BorderStyle {
    rectangle(0), circle(1), rounded_rectangle(2);
}
```

Border related attributes are listed as shown next : 
   * **show_border** : show or hide the border, default value _False_
   * **border_color** : customize the border with specific color, default value _Color.BLACK_
   * **border_style** : the style could be one the enumeration elements : **rectangle** , **circle** or **rounded_rectangle**, default value _BorderStyle.rectangle_
   * **border_radius_rx** : set corner radius on x axis, default value _50_
   * **border_radius_ry** : set corner radius on y axis, default value _50_

Example 1 | Example 2 | Example 3
:---:|:---:|:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/border/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/border/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/border/3.png)

### 4. The background : 
The time counter type could have also a circular, rectangle or rounded corner rectangle background that can add a more custom UI touch.
   * **clock_background** : set a custom drawable background for the clock, default value _NULL_

Example 1 | Example 2 
:---:|:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/background/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/time_counter/background/2.png) |
