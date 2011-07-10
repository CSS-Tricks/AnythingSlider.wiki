Wiki: [Home](https://github.com/ProLoser/AnythingSlider/wiki) | [FAQ](https://github.com/ProLoser/AnythingSlider/wiki/FAQ) | [Setup](https://github.com/ProLoser/AnythingSlider/wiki/Setup) | [Usage](https://github.com/ProLoser/AnythingSlider/wiki/Usage) ( [Appearance](https://github.com/ProLoser/AnythingSlider/wiki/Appearance-Options) , [Navigation](https://github.com/ProLoser/AnythingSlider/wiki/Navigation-Options) , [Slideshow](https://github.com/ProLoser/AnythingSlider/wiki/Slideshow-Options) , [Callbacks & Events](https://github.com/ProLoser/AnythingSlider/wiki/Callbacks-and-Events) , [Video](https://github.com/ProLoser/AnythingSlider/wiki/Video) , [Interactivity & Misc](https://github.com/ProLoser/AnythingSlider/wiki/Interactivity-and-Miscellaneous-Options) ) [Change](https://github.com/ProLoser/AnythingSlider/wiki/Change-Log) | [Credits](https://github.com/ProLoser/AnythingSlider/wiki/Credits)

##**AnythingSlider jQuery Plugin**

*Just what the world needs, another jQuery slider. YAWN.* I know, check this one out though, it’s got lots of cool features.

Here on CSS-Tricks, I’ve created a number of different sliders. Three, in fact. A [“featured content”](http://css-tricks.com/creating-a-slick-auto-playing-featured-content-slider/) slider, a [“start/stop slider”](http://css-tricks.com/startstop-slider/), and [“moving boxes”](http://css-tricks.com/moving-boxes/). Each of them had some cool interesting feature that I needed to build at the time. All were well-received, but as is the case with these things, people want them to do X, Y, and Z in addition to what they already did.

This new AnythingSlider is an attempt at bringing together the functionality of all of those previous sliders and adding new features. In other words, to create a really “full featured” slider that could be widely useful. This is the first time (on CSS-Tricks) that one of these sliders is an actual plugin as well, which should make implementing it and customizing it much easier.

##**Blog postings**:
* [Original AnythingSlider](http://css-tricks.com/anythingslider-jquery-plugin/)
* [AnythingSlider v1.4](http://css-tricks.com/anythingslider-1-4/)

##**CMS Plugins for AnythingSlider**:
* [Moving Type](http://plugins.movabletype.org/anythingslider/)
* WordPress: [Free](http://webdevnews.com.ar/go/18272/WordPress_%E2%80%BA_AnythingSlider_for_WordPress_%C2%AB_WordPress_Plugins) & [Licensed](http://codecanyon.net/item/wordpress-anything-slider-banner-manager/229507)
* [Joomla Module](http://www.dnote.nl/index.php?option=com_content&view=article&id=40&Itemid=33) (Last updated 6/2010; for AnythingSlider v1.2.1)


##**Demos**

###**Main Demos**

* [Main](http://proloser.github.com/AnythingSlider/)
* [Simple](http://proloser.github.com/AnythingSlider/simple.html) (basic setup)
* [Expanding](http://proloser.github.com/AnythingSlider/expand.html) (shows how the slider will expand)
* [Video extension](http://proloser.github.com/AnythingSlider/video.html)
* [FX extension](http://proloser.github.com/AnythingSlider/demos.html) (Special FX)

###**Appearance**
* [External Captions](http://jsfiddle.net/Mottie/Cm479/1/)
* [Fade Transition](http://jsfiddle.net/Mottie/Cm479/2/) (using FX extension, see the [post](http://css-tricks.com/forums/discussion/5071/anything-slider-help-change-animation-to-fade/) asking about it)
* [Multiple slides](http://jsfiddle.net/Mottie/Cm479/3/)

###**Functionality**
* [Activate/Deactive](http://jsfiddle.net/Mottie/Cm479/4/) (see [issue #85](https://github.com/ProLoser/AnythingSlider/issues/85))
* [Add Mobile Swipe](http://jsfiddle.net/Mottie/Cm479/5/) (Not tested: Include [jQuery Mobile](http://jquerymobile.com/ for swipe support)).
* [Flickr Feed to AnythingSlider](http://jsfiddle.net/Cm479/248/) - Thanks to [Jamy & TheDoc](http://css-tricks.com/forums/discussion/12725/anythingslider-json-flickr-addition-ie-not-joining-the-party).
* [Lazy Image Loading](http://jsfiddle.net/Mottie/Cm479/6/) - Images in cloned panels are allowed to load, but the other unseen images aren't loaded until the panel comes into view.
* [Resizable Accordion](http://jsfiddle.net/Mottie/Cm479/7/) - Resize AnythingSlider height to match accordion height.

###**Navigation**
* [Custom, External navigation controls](http://jsfiddle.net/Mottie/Cm479/8/)
* [Moving navigation controls](http://jsfiddle.net/Mottie/Cm479/9/) using the "appendControlsTo" option
* [Add Prev & Next buttons](http://jsfiddle.net/Mottie/Cm479/10/) with the navigation controls
* Greyscale thumbnails, using [css](http://jsfiddle.net/Mottie/Cm479/11/) or the "slideComplete" [callback](http://jsfiddle.net/Mottie/Cm479/12/) (see [issue #86](https://github.com/ProLoser/AnythingSlider/issues/86))

##**Features**

* Panels are HTML Content (can be anything).
* Multiple AnythingSliders allowable per-page.
* Add or remove content, then easily update the slider.
* Themes can be applied to individual sliders.
* Infinite/Continuous sliding (always slides in the direction you are going, even at "last" slide). This can be disabled.
* Show multiple slides within AnythingSlider at once. **New in version 1.5.14**
* Expand the slider to fit inside of its container (so it now works with full width or any percentage width fluid layouts). **New in version 1.5.16**
* Optionally resize each panel (specified per panel in css).
* Optional Next / Previous Panel Arrows.
* Use keyboard navigation or tabs that are built and added dynamically (any number of panels).
* Link to specific slides or go forward or back one slide from static text links - go to Slide 4 (Quote #2) in second example.
* Each panel has a hashtag (can link directly to specific panels).
* Optional custom function for formatting navigation text.
* Auto-playing slideshow (optional feature, can start playing or stopped).
* Pauses slideshow on hover (optional).
* Optionally play the slideshow once through, stopping on the last page.
* Extend the script by binding to custom events.
* Optional FX extension to add animation to panels elements as they scroll into and out of view. See the [demo page](http://proloser.github.com/AnythingSlider/demos.html).
* Optional Video extension allows video to pauses playing when not in view and resumes when in view (if files are hosted on the web). This currently works for YouTube, Vimeo and HTML5 video. **New in version 1.6!**
* Works with jQuery 1.4+, but can be made to work with jQuery v1.3.2 by uncommenting code (in the non-minified version).

##**Known Problems**

* Adding a video into the first or last slide will cause an error in IE8. 
 * This problem is due to a problem with jQuery v1.5+ and does not occur in older jQuery versions - [bug report](http://bugs.jquery.com/ticket/9587)
 * To get around this problem you have a few options:
     * Don't have a video object in the first or last slide. If using YouTube or Vimeo, switch to the new iframe format.
     * Use jQuery 1.4.4 or older - the error doesn't occur.
     * Set your `infiniteSlides` option to `false` - no slides are cloned.

***
Wiki: [Home](https://github.com/ProLoser/AnythingSlider/wiki) | [FAQ](https://github.com/ProLoser/AnythingSlider/wiki/FAQ) | [Setup](https://github.com/ProLoser/AnythingSlider/wiki/Setup) | [Usage](https://github.com/ProLoser/AnythingSlider/wiki/Usage) ( [Appearance](https://github.com/ProLoser/AnythingSlider/wiki/Appearance-Options) , [Navigation](https://github.com/ProLoser/AnythingSlider/wiki/Navigation-Options) , [Slideshow](https://github.com/ProLoser/AnythingSlider/wiki/Slideshow-Options) , [Callbacks & Events](https://github.com/ProLoser/AnythingSlider/wiki/Callbacks-and-Events) , [Video](https://github.com/ProLoser/AnythingSlider/wiki/Video) , [Interactivity & Misc](https://github.com/ProLoser/AnythingSlider/wiki/Interactivity-and-Miscellaneous-Options) ) [Change](https://github.com/ProLoser/AnythingSlider/wiki/Change-Log) | [Credits](https://github.com/ProLoser/AnythingSlider/wiki/Credits)