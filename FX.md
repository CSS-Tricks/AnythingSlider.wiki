Wiki: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] ( [Appearance](Appearance-Options) , [Navigation](Navigation-Options) , [Slideshow](Slideshow-Options) , [Callbacks & Events](Callbacks-and-Events) , [[Video]], [[FX]] , [Interactivity & Misc](Interactivity-and-Miscellaneous-Options) ) [Change](Change-Log) | [[Credits]]

##**Sections**

1. Default Options

##**Default Options**

```javascript
$('#slider')
  .anythingSlider({
    // slider options
  })
  .anythingSliderFx({
    // FX definitions
    // 'class or ID'  : [ 'predefined-FX', 'distance', 'time', 'easing' ]
  },{
    // FX options
    easing     : 'swing', // Default FX easing
    timeIn     : 400,     // Default time for in FX animation
    timeOut    : 350,     // Default time for out FX animation - when using predefined FX, this number gets divided by 2
    stopRepeat : false    // When true, the FX will not repeat when clicking on the current navigation tab.
  });
```

##**More Coming Soon...**