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
clock.setClockTtyle(ClockType.ClockType.stopwatch);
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
    app:values_color="@color/red"
    app:values_font="@font/hunters"
    app:clock_type="stopwatch"/>
```
```java
Clock stopwatch = findViewById(R.id.stopwatch);
stopwatch.setStopwatchTypeFace(R.font.hunters);

// or using StopwatchThemeBuilder class

StopwatchTheme stopwatchTheme = new StopwatchTheme.StopwatchThemeBuilder()
           .setBorderColor(R.color.dark_blue)
           .setValuesFont(R.font.hunters)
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

### 2. The font : 
Numbers font could also be modified and changed by using @font resources.
   * **stopwatch_font** : change the default font , default value _R.font.proxima_nova_regular_.

Example 1 | Example 2 
:---:|:---: 
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/font/1.png) |

### 3. The border : 
The stopwatch type could handle a border, which could be customized in terms of color and of corners radius value in order to get various themes.

Clock class offers a new enumeration to handle different border shapes. 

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
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/border/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/border/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/border/3.png)

### 4. The background : 
The stopwatch type could have also a circular, rectangle or rounded corner rectangle background that can add a more custom UI touch.
   * **clock_background** : set a custom drawable background for the clock, default value _NULL_

Example 1 | Example 2 | Example 3
:---:|:---: |:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/background/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/background/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/stopwatch/background/3.png)|
