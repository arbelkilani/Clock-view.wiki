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

Attribute 	   | Type          | Description    | Default value
------------ | ------------- | ------------- | ------------- | 
clockBackground | Reference | set a custom drawable background for the clock.<br/>Example : clock.setClockBackground(R.drawable.background_7); | null
showCenter  | boolean | show clock center or not<br/> | false 
centerInnerColor | Color | clock center innner color <br/> example = setCenterInnerColor(R.color.black); | Color.LTGRAY
centerOuterColor | Color | clock center border color <br/> example = setCenterOuterColor(R.color.black); | Color.BLACK
showBorder | boolean | enable or disable showing border for analogical type. | false
borderColor | Color | set color for the clock border once showBorder set to true. | Color.BLACK
showHoursProgress | boolean | enable showing hours circular progress | false
hoursProgressColor | Color | set color for the circular progress that show hours value. | Color.BLACK
showMinutesProgress | boolean | enable showing minutes circular progress. | false
minutesProgressColor | Color | set color for the circular progress that show minutes value. | Color.BLACK
minutesProgressFactor | float | set factor for the miutes progress position, should be between <b>0.2f</b> and <b>0.5f</b> | 0.4f
showSecondsProgress | boolean | enable showing seconds circular progress. | false
secondsProgressColor | Color | set color for the circular progress that show seconds value. | Color.BLACK
secondsProgressFactor | float | set factor for the seconds progress position, should be between <b>0.2f</b> and <b>0.9f</b> | 0.7f
showSecondsNeedle | boolean | enable showing needle for the seconds value.<br/> | false
secondsNeedleColor | Color | set color for the seconds needle once showSecondsNeedle is set to true. | Color.BLACK
hoursNeedleColor | Color | set color for the hours needle. | Color.BLACK
minutesNeedleColor | Color | set color for the minutes needle. | Color.BLACK
showDegrees | boolean | enable showing or hiding degrees. | false
degreesColor | Color | set degrees color. | Color.BLACK
clockDegreeType | ClockDegreeType | degrees could be on line, circle or square shapes. | ClockDegreeType.line
clockDegreeStep | ClockDegreeStep | degrees could be set in 3 types : <b>quarter</b>, <b>full</b> or <b>twelve</b>. | ClockDegreeStep.full
showHoursValues | boolean | show clock hours values | false
hoursValuesColor | Color | set color for hours values. | Color.BLACK
hoursValuesFont | Reference | set font for hours values.<br/> Example : clock.setHoursValuesTypeFace(R.font.hunters); | R.font.proxima_nova_thin
clockValueType | ClockValueType | set values type, it could be <b>none</b>, <b>roman</b>, or <b>arabic</b> | ClockValueType.none
clockValueDisposition | ClockValueDisposition | change methods of hours values disposition, it could be either <b>regular</b> or <b>alternate</b>. | ClockValueDisposition.regular
clockValueStep | ClockValueStep | user could enable showing all hours values or just four of them. Values could be <b>quarter</b> or <b>full</b>. | ClockValueStep.full
showMinutesValues | boolean | enable or not showning minutes values. | false
minutesValuesFactor | float | set factor for minutes values disposition. Should be between <b>0.2f</b> and <b>0.9f</b> | 0.4f



