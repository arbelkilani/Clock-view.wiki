To set the analogical mode for the clock object you can use both xml or java implementation. 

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


