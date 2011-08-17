Wiki: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] ( [Appearance](Appearance-Options) , [Navigation](Navigation-options) , [Slideshow](Slideshow-Options) , [Callbacks & Events](Callbacks-and-Events) , [[Video]], [[FX]] , [Interactivity & Misc](Interactivity-and-Miscellaneous-Options) ) [Change](Change-log) | [[Credits]]

##**Sections**

1. Default Options
2. FX Builder (Bookmarklet)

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
    stopRepeat : false,   // When true, the FX will not repeat when clicking on the current navigation tab.
    outFxBind  : 'slide_init',    // When outFx animations are called
    inFxBind   : 'slide_complete' // When inFx animations are called
  });
```

##**AnythingSlider FX Builder**

* The bookmarklet on [this page](http://mottie.github.com/AnythingSlider-Fx-Builder/) allows you to run the FX builder on any of your pages that have AnythingSlider.
* The builder allows you to try out and plan the specific effects (FX) you want to apply to your slider.
* Add effects to the slider. Test individual or all listed FX live.
* When building is complete, click the code button and the builder will output the actual FX code to paste inside of the anythingSliderFX options.
* For more detailed instructions, look at this [readme file](https://github.com/Mottie/AnythingSlider-Fx-Builder)



##**More Coming Soon...**

***
Wiki: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] ( [Appearance](Appearance-Options) , [Navigation](Navigation-options) , [Slideshow](Slideshow-Options) , [Callbacks & Events](Callbacks-and-Events) , [[Video]], [[FX]] , [Interactivity & Misc](Interactivity-and-Miscellaneous-Options) ) [Change](Change-log) | [[Credits]]