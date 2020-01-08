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
clock.setClockType(ClockType.numeric);
```

As defined in the analogical section, attributes to customize more the **numeric** clock type are offered by the library and could be set by either XML or Java implementations.

```xml
<com.arbelkilani.clock.Clock
    android:id="@+id/clock"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:values_color="@color/red"
    app:numeric_format="hour_24"
    app:clock_type="numeric"/>
```
```java
Clock clock = findViewById(R.id.clock);
clock.setClockTyle(ClockType.numeric);
clock.setValuesColor(R.color.colorPrimaryDark);

// or using NumericThemeBuilder class

NumericTheme numericTheme = new NumericTheme.NumericThemeBuilder()
          .format(ClockNumericFormat.hour_12)
          .setNumbersColor(R.color.orange)
          .build();
clock.setNumericTheme(numericTheme);
```
### 1. The format : 
For numeric clock, it could be in two different formats: either 24-hours format, or 12-hours format with AM, PM indications.
This attribute is based on a related enumeration. 

```java
public enum NumericFormat {
    hour_12(0), hour_24(1);
}
```
which can be used by the following attribute : 

   * **numeric_format** : format could be either **hour_12** or **hour_24**, default value _NumericFormat.hour_12_

Example 1 | Example 2 
:---:|:---: 
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/numeric/format/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/numeric/format/2.png) |

### 2. The color : 
The developer can change numbers color in order to adapt the clock widget to his own application palette.
   * **values_color** : color of the minutes and seconds values, default value _Color.BLACK_

Example 1 | Example 2 
:---:|:---: 
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/numeric/color/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/numeric/color/3.png) |

### 3. The font : 
The developer can set his custom font to the shown values.
   * **values_color** : color of the minutes and seconds values, default value _Color.BLACK_

Example 1 | Example 2 
:---:|:---: 
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/numeric/font/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/numeric/font/3.png) |

### 4. The seconds (show/hide) : 
By default, the **numeric** clock is based on hours and minutes values. Developers have the choice to show or hide second values in both formats.
   * **numeric_show_seconds** : show or hide seconds values, default value _False_

Example 1 | Example 2 
:---:|:---: 
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/numeric/seconds/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/numeric/seconds/2.png) |