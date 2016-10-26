## <a name="Customize the appearance"></a>
# FSCalendar provides two ways to customize the appearance:
	• FSCalendarAppearance：used to customization of global appearance properties.
	• FSCalendarDelegateAppearance：customization for a day’s appearance properties.
# Appearance classification
- [Text color](#Text color)
- [Text](#Text)
- [Background,frame,event bots](#Background,frame,event dots)
- [Other properties](#Other properties)
	- [Example](#Example)
	- [Result](#Result)
- [FeedBack or Contact](#FeedBack or Contact)
	
	
## <a name="Text color"></a>Text color
	•	FSCalendarAppearance
![](http://upload-images.jianshu.io/upload_images/1940172-48542e375491101a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

	• FSCalendarDelegateAppearance
![](http://upload-images.jianshu.io/upload_images/1940172-eb3fbbf74af7c75e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
## <a name="Text"></a>Text
![](http://upload-images.jianshu.io/upload_images/1940172-114843e416a689f7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
The font size in the cell is auto-adapted by default,and you need to turn off auto-negotiation first. Otherwise the font size will not change.
```objc
calendar.appearance.adjustsFontSizeToFitContentSize = NO; // turn off auto-negotiation
```
## <a name="Background,frame,event bots"></a>Background,frame,event bots
	•	FSCalendarAppearance
![](http://upload-images.jianshu.io/upload_images/1940172-137d68e6bf6e3000.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

	• FSCalendarDelegateAppearance
![](http://upload-images.jianshu.io/upload_images/1940172-c9139c7847ccfd85.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
## <a id="Other properties"></a>Other properties
```objc
// 1.0=circle，0.0=square，0.0-1.0=angle
@property (assign, nonatomic) CGFloat borderRadius;
```
#### <a name="Example"></a>Example:
```
calendar.appearance.borderRadius = 0; // set the square cell
```
`Or the way to achieve FSCalendarDelegateAppearance-calendar:appearance:borderRadiusForDate`
#### <a name="Result"></a>Result：
![](http://upload-images.jianshu.io/upload_images/1940172-1d0782c1350895dd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/320)
```objc
@property (assign, nonatomic) FSCalendarCaseOptions caseOptions;
// delimit typedef NS_OPTIONS(NSUInteger, FSCalendarCaseOptions) {
    // month text
    FSCalendarCaseOptionsHeaderUsesDefaultCase      = 0, // June 2016
    FSCalendarCaseOptionsHeaderUsesUpperCase        = 1, // JUNE 2016
    // week text
    FSCalendarCaseOptionsWeekdayUsesDefaultCase     = 0 << 4, // Sun、Mon、Tue、Wed、Thu、Fri、Sat; 周日、周一、周二、周三、周四、周五、周六
    FSCalendarCaseOptionsWeekdayUsesUpperCase       = 1 << 4, // SUN、MON、TUE、WED、THU、FRI、SAT; 周日、周一、周二、周三、周四、周五、周六
    FSCalendarCaseOptionsWeekdayUsesSingleUpperCase = 2 << 4, // S、M、T、W、T、F、S; 日、一、二、三、四、五、六
};
```
####Example：
![](http://upload-images.jianshu.io/upload_images/1940172-cd47cad0da93fbad.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/320)
```objc
calendar.appearance.caseOptions = FSCalendarCaseOptionsHeaderUsesUpperCase | FSCalendarCaseOptionsWeekdayUsesUpperCase;
```
####Result：
![](http://upload-images.jianshu.io/upload_images/1940172-cd47cad0da93fbad.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/320)
```objc
/**
* Represent the format of the month displayed.
*/
@property (strong, nonatomic) NSString *headerDateFormat;
```

####Example：
```objc
calendar.appearance.headerDateFormat = @"yyyy年MM月"；
```
####Result：
![](http://upload-images.jianshu.io/upload_images/1940172-0bc28371c88f80cc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/320)
```objc
/**
 * The alpha value of month label staying on the fringes.This property controls the transparency of the ‘Last       month’ and ‘Next month’ tags at rest.
 */
@property (assign, nonatomic) CGFloat  headerMinimumDissolvedAlpha;

```
####Example:
![](http://upload-images.jianshu.io/upload_images/1940172-24ead6a6ca3e0842.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/320)
```objc
calendar.appearance.headerMinimumDissolvedAlpha = 0;
```
####Result:
![](http://upload-images.jianshu.io/upload_images/1940172-c6c008b20602f0c5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/320)
---
## <a name="FeedBack or Contact"></a>FeedBack or Contact
* weibo:[@WenChaoD](http://weibo.com/WenchaoD)
* Twitter:[@WenChaoD](https://twitter.com/WenchaoD)