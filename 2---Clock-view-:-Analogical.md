To set the **analogical** mode for the **Clock** object you can use either XML or Java implementation. 

```xml
<com.arbelkilani.clock.Clock
   android:id="@+id/clock"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   app:clock_type="analogical" />
```
```java
Clock clock = findViewById(R.id.clock);
clock.setClockType(ClockType.analogical);
```

By choosing to set the **analogical** type, the **Clock** class offer, developers over _15 attributes_ in order to help them to _customize_ their own style or features for the Clock object created. 

All the attributes could be set either using XML attributes in the Clock tag or using Java code as shown in the next example : 

```xml
<com.arbelkilani.clock.Clock
   android:id="@+id/clock"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   app:show_center="true"
   app:center_inner_color="@color/orange"/>
```
```java
Clock clock = findViewById(R.id.clock);
clock.setClockBackground(R.drawable.background_1);
clock.setShowCenter(true);
clock.setShowHoursValues(true);

// or using ClockThemeBuilder class

AnalogicalTheme analogicalTheme = new AnalogicalTheme.AnalogicalThemeBuilder()
         .setShowBorder(true)
         .setBorderColor(R.color.blue)
         .setShowProgress(true)
         .build();
clock.setTheme(analogicalTheme);
```

### 1. The center : 
A little circle that is located inside the hole circular view for the clock and link between different needles.
   * **show_center** : either show or hide center between needles, default value _false_.
   * **center_inner_color** : color of the center, default value _Color.BLACK_
   * **center_outer_color** : color of a border around the center, default value _Color.LTGRAY_

Example 1 | Example 2 | Example 3
:---:|:---: |:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/center/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/center/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/center/3.png)|

### 2. The border : 
Analogical Clock is a circular shape, so it could have or not a border.
   * **show_border** : either show or hide circular border, default value _false_.
   * **border_color** : define a color for the border, default value _Color.BLACK_

Example 1 | Example 2 | Example 3
:---:|:---: |:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/border/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/border/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/border/3.png)|

### 3. The progress : 
In order to create a custom UI, we use the progress that presents hours, minutes or even seconds values in related circular progress. 
Developers are free to choose which progress to _show_ or _hide_, define their _colors_ and their _thickness factor_
   * **show_progress** : enable showing hours circular progress, default value _false_
   * **progress_color** : set color for the circular progress that show hours value., default value _Color.LTGRAY_
   * **show_minutes_progress** : enable showing minutes circular progress, default value _false_
   * **minutes_progress_color** : set color for the circular progress that show minutes value, default value _Color.BLACK_
   * **minutes_progress_factor** : set factor for the miutes progress position, should be between **0.2f** and **0.5f**, default value _0.4f_
   * **show_seconds_progress** : enable showing seconds circular progress, default value _false_
   * **seconds_progress_color** : set color for the circular progress that show seconds value, default value _Color.BLACK_
   * **seconds_progress_factor** : set factor for the seconds progress position, should be between **0.2f** and **0.9f**, default value _0.7f_

Example 1 | Example 2 | Example 3
:---:|:---: |:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/progress/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/progress/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/progress/3.png)|

### 4. The needles : 
Analogical Clock has basically 2 needles, one for the hours and a second for the minutes values.
Developers can choose to add or not a needle for the second's value and change all needles color.
   * **show_seconds_needle** : enable showing needle for the seconds value, default value _false_.
   * **seconds_needle_color** : set color for the seconds needle once showSecondsNeedle is set to true, default value _Color.BLACK_
   * **hours_needle_color** : set color for the hours needle, default value _Color.BLACK_
   * **minutes_needle_color** : set color for the minutes needle, default value _Color.BLACK_

Example 1 | Example 2 | Example 3
:---:|:---: |:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/needle/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/needle/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/needle/3.png)|

### 5. The degrees : 
Degrees are also a UI feature that helps developers to image their own design for the Analogical Clock.
Developers can also choose either to show or hide the degrees and more important two more enumerations could be used to define **degree type** and **disposition steps**. 
```java
public enum DegreeType {
    line(0), circle(1), square(2);
}
```

```java
public enum DegreesStep {
    quarter(90), full(6), twelve(30);
}
```
which means the listed attributes : 
   * **show_degree** : enable showing or hiding degrees, default value _false_.
   * **degree_color** : set degrees color., default value _Color.BLACK_
   * **degree_type** : degrees could be on **line**, **circle** or **square** shapes, default value _ClockDegreeType.line_
   * **degree_step** : degrees could be set in 3 types : **quarter**, **full** or **twelve**., _ClockDegreeStep.full_

Example 1 | Example 2 | Example 3
:---:|:---: |:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/degree/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/degree/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/degree/3.png)|

### 6. The values : 
Values are the biggest concentration of attributes because they can enormously define how much the developer is on customizing his own widget. 
More than enabling the Show/Hide features or the colors, developers can also define the **font type** of the shown values, the **thickness factor**, and **type**, **disposition**, and **step** which are defined as enumerations. 

```java
public enum ValueType {
    none(-1), roman(0), arabic(1);
}
```

```java
public enum ValueDisposition {
    regular(-1), alternate(0);
}
```

```java
public enum ValueStep {
    quarter(90), full(30);
}
```

which lead us to the following attributes : 
   * **values_font** : set font for the values, default value _R.font.proxima_nova_thin_.
   * **values_color** : set color for the values, default value _Color.BLACK_
   * **show_hours_values** : show clock hours values, default value _false_
   * **hours_values_color** : set color for hours values, default value _Color.BLACK_
   * **hours_values_font** : set font for hours values, default value _R.font.proximanovathin_
   * **show_minutes_value** : enable or not showning minutes values, default value _false_.
   * **minutes_values_factor** :  set factor for minutes values disposition. Should be between **0.2f** and **0.9f**, default value _0.4f_
   * **clock_value_step** :  set the value step either **quarter** or **full**, default value _ValueStep.full_
   * **clock_value_type** :  2 more types could be set : **Romain** or **Arabic**, default value _ValueType.none_
   * **clock_value_disposition** :  set the disposition of the hours values, default value _ValueDisposition.regular_

Example 1 | Example 2 | Example 3
:---:|:---: |:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/values/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/values/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/values/3.png)|

### 7. Background : 
The analogical clock could have also a circular background that can add a more custom UI touch.
   * **clock_background** : set a custom drawable background for the clock, default value _NULL_

Example 1 | Example 2 | Example 3
:---:|:---: |:---:
![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/bg/1.png)  |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/bg/2.png) |![](https://raw.githubusercontent.com/arbelkilani/Clock-view/master/wiki/analogical/bg/3.png)|
