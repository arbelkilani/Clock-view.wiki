To set the **analogical** mode for the **Clock** object you can use either xml or java implementation. 

```xml
<com.arbelkilani.clock.Clock
   android:id="@+id/clock"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   app:clock_type="analogical" />
```
```java
Clock clock = findViewById(R.id.clock);
clock.setStyle(ClockType.analogical);
```

By choosing to set the **analogical** type, the **Clock** class offer, developers over _15 attributes_ in order to help them to _customize_ their own style or features for the Clock object created : 

### 1. The center : 
A little circle that is located inside the hole circular view for the clock and link between different needles.
   * **show_center** : either show or hide center between needles, default value _false_.
   * **center_inner_color** : color of the center, default value _Color.LTGRAY_
   * **center_outer_color** : color of a border around the center, default value _Color.BLACK_

### 2. The border : 
Analogical Clock is a circular shape, so it could have or not a border.
   * **show_border** : either show or hide circular border, default value _false_.
   * **border_color** : define a color for the border, default value _Color.BLACK_
