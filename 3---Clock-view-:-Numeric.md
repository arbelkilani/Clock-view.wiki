To set the **numeric** mode for the **Clock** object you can use either XML or Java implementation. 

```xml
<com.arbelkilani.clock.Clock
   android:id="@+id/clock"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   app:clock_type="numeric" />
```
```java
Clock clock = findViewById(R.id.clock);
clock.setStyle(ClockType.numeric);
```

As defined in the analogical section, attributes to customize more the **numeric** clock type are offered by the library and could be set by either XML or Java implementations.

```xml
<com.arbelkilani.clock.Clock
    android:id="@+id/clock"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:numbers_color="@color/red"
    app:numeric_format="hour_24"
    app:clock_type="numeric"/>
```
```java
Clock clock = findViewById(R.id.clock);
clock.setStyle(ClockType.numeric);
clock.setNumbersColor(R.color.colorPrimaryDark);

// or using NumericThemeBuilder class

NumericTheme numericTheme = new NumericTheme.NumericThemeBuilder()
          .format(ClockNumericFormat.hour_12)
          .setNumbersColor(R.color.orange)
          .build();
clock.setNumericTheme(numericTheme);
```

### 1. The color : 
The developer can change numbers color in order to adapt the clock widget to his own application palette.
   * **numbers_color** : color of the analogical numbers, default value _Color.BLACK_

Example 1 | Example 2 
:---:|:---: 
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/numeric/color/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/numeric/color/3.png) |