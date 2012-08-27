Wiki: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] ( [Appearance](https://github.com/CSS-Tricks/AnythingSlider/wiki/Appearance-Options) , [Navigation](https://github.com/CSS-Tricks/AnythingSlider/wiki/Navigation-options) , [Slideshow](https://github.com/CSS-Tricks/AnythingSlider/wiki/Slideshow-Options) , [Callbacks](https://github.com/CSS-Tricks/AnythingSlider/wiki/Callbacks-and-Events) , [[Video]], [[Audio]], [[FX]] , [Interactivity](https://github.com/CSS-Tricks/AnythingSlider/wiki/Interactivity-and-Miscellaneous-Options) ) | [[Themes]] | [Change](https://github.com/CSS-Tricks/AnythingSlider/wiki/Change-log) | [[Credits]]

Sections: <a href="#options">Default Options</a> | <a href="#animatecss">Using animate.css</a> | <a href="#builder">FX Builder</a>

# **<a name="options">Default Options</a>**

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
    dataAnimate: 'data-animate'   // data attribute containing the animate.css class names to add for in and out fx
  });
```

# **<a name="animatecss">AnythingSlider FX using the animate.css library</a>**

* Please refer to the [animate.css demo page](http://daneden.me/animate/) for a better idea of what's available.
* As of AnythingSlider version 1.7.21, the FX extension was updated to allow using the animate.css library.
* When setting up the slider, include the FX extension and the following inline data attribute. Inside the data attribute, the in animation and out animation inside separated by a comma.

    ```html
    <ul id="slider">
      <!-- data-animate="IN animation, OUT animation" can be applied
           to the panel or ANY element inside the panel -->
      <li data-animate="rotateInDownLeft, rotateOutDownRight"> </li>
      <li data-animate="rotateIn, rotateOut"> </li>
      <li data-animate="flipInX, flipOutX"> </li>
      <li data-animate="rotateInUpLeft, rotateOutUpRight"> </li>
    </ul>
    ```

    Initialize the script

    ```javascript
    $('#slider')
      .anythingSlider({
        animationTime      : 0,  // no jQuery animation - no sliding left/right
        delayBeforeAnimate : 500 // add delay before switching so you can see the css3 animation
      })
      .anythingSliderFx(
        {},    // no fx animation, it's all css baby!
        {
          dataAnimate: 'data-animate' // data attribute containing the in and out animation.css class names to use
        }
      );
    ```

# **<a name="builder">AnythingSlider FX Builder</a>**

* The bookmarklet on [this page](http://css-tricks.github.com/AnythingSlider-Fx-Builder/) allows you to run the FX builder on any of your pages that have AnythingSlider.
* The builder allows you to try out and plan the specific effects (FX) you want to apply to your slider.
* Add effects to the slider. Test individual or all listed FX live.
* When building is complete, click the code button and the builder will output the actual FX code to paste inside of the anythingSliderFX options.
* For more detailed instructions, look at this [readme file](https://github.com/CSS-Tricks/AnythingSlider-Fx-Builder)

# **<a name="more">More Coming Soon...</a>**

***
Wiki: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] ( [Appearance](https://github.com/CSS-Tricks/AnythingSlider/wiki/Appearance-Options) , [Navigation](https://github.com/CSS-Tricks/AnythingSlider/wiki/Navigation-options) , [Slideshow](https://github.com/CSS-Tricks/AnythingSlider/wiki/Slideshow-Options) , [Callbacks](https://github.com/CSS-Tricks/AnythingSlider/wiki/Callbacks-and-Events) , [[Video]], [[Audio]], [[FX]] , [Interactivity](https://github.com/CSS-Tricks/AnythingSlider/wiki/Interactivity-and-Miscellaneous-Options) ) | [[Themes]] | [Change](https://github.com/CSS-Tricks/AnythingSlider/wiki/Change-log) | [[Credits]]