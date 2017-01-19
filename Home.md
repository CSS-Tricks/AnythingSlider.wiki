#**AnythingSlider jQuery Plugin**

*Just what the world needs, another jQuery slider. YAWN.* I know, check this one out though, it’s got lots of cool features.

Here on CSS-Tricks, I’ve created a number of different sliders. Three, in fact. A [“featured content”](http://css-tricks.com/creating-a-slick-auto-playing-featured-content-slider/) slider, a [“start/stop slider”](http://css-tricks.com/startstop-slider/), and [“moving boxes”](http://css-tricks.com/moving-boxes/). Each of them had some cool interesting feature that I needed to build at the time. All were well-received, but as is the case with these things, people want them to do X, Y, and Z in addition to what they already did.

This new AnythingSlider is an attempt at bringing together the functionality of all of those previous sliders and adding new features. In other words, to create a really “full featured” slider that could be widely useful. This is the first time (on CSS-Tricks) that one of these sliders is an actual plugin as well, which should make implementing it and customizing it much easier.

#**Blog postings**:
* [Original AnythingSlider](http://css-tricks.com/anythingslider-jquery-plugin/)
* [AnythingSlider v1.4](http://css-tricks.com/anythingslider-1-4/)
* [AnythingSlider v1.8+](http://css-tricks.com/examples/AnythingSlider/)

#**CMS Plugins for AnythingSlider**:
* [Movable Type](http://plugins.movabletype.org/anythingslider/)
* WordPress: [Free](http://wordpress.org/extend/plugins/anythingslider-for-wordpress/) & [Licensed](http://codecanyon.net/item/wordpress-anything-slider-banner-manager/229507)
* [Joomla 2.5 Mod](https://github.com/CSS-Tricks/mod_anythingslider) (original [Joomla Module](http://www.dnote.nl/index.php?option=com_content&view=article&id=40&Itemid=33), Last updated 6/2010; for AnythingSlider v1.2.1)
* [SPIP plugin](http://plugins.spip.net/anythingslider.html?lang=en)

#**Useful Additions**
* [AnythingSlider Themes](http://css-tricks.github.com/AnythingSlider-Themes) ([repo](https://github.com/CSS-Tricks/AnythingSlider-Themes)).
* [AnythigSlider FX Builder](http://css-tricks.github.com/AnythingSlider-Fx-Builder/) ([repo](https://github.com/CSS-Tricks/AnythingSlider-Fx-Builder)).

#**Demos**

##**Main Demos**

* [Main](http://css-tricks.github.com/AnythingSlider/).
* [Simple](http://css-tricks.github.com/AnythingSlider/simple.html) (basic setup).
* [Expanding](http://css-tricks.github.com/AnythingSlider/expand.html) (shows how the slider will expand).
* [Video extension](http://css-tricks.github.com/AnythingSlider/video.html).
* [FX extension](http://css-tricks.github.com/AnythingSlider/demos.html) (Special FX).
* [CSS3](http://css-tricks.github.com/AnythingSlider/css3.html) demo using the FX extension with the [animate.css](http://daneden.me/animate/) library.

##**Appearance**
* Change slideshow delay for different slides (also in the [FAQ](https://github.com/CSS-Tricks/AnythingSlider/wiki/FAQ#wiki-delay)): [Method 1](http://jsfiddle.net/Mottie/ycUB6/100/) / [Method 2](http://jsfiddle.net/Mottie/ycUB6/101/).
* [External Captions](http://jsfiddle.net/Mottie/ycUB6/34/).
* [Popup Captions](http://jsfiddle.net/Mottie/ycUB6/35/).
* Fade Transition:
  * [true cross-fade](http://jsfiddle.net/Mottie/ycUB6/36/) (version 1.8+).
  * [with FX extension](http://jsfiddle.net/Mottie/ycUB6/37/) (see the [post](http://css-tricks.com/forums/discussion/5071/anything-slider-help-change-animation-to-fade/) asking about it) - formatting change in v1.7.11.
  * [without FX extension](http://jsfiddle.net/Mottie/ycUB6/38/) (thanks [samf3](https://github.com/samf3)!).
  * [without FX and using fadeTo](http://jsfiddle.net/Mottie/ycUB6/39/) (thanks [hubsmile](https://github.com/hubsmile)!). See [this issue](https://github.com/CSS-Tricks/AnythingSlider/issues/251) for more details on how/why to use it.
* [Multiple slides](http://jsfiddle.net/Mottie/ycUB6/40/).
* [Multiple slides based on browser width](http://jsfiddle.net/Mottie/ycUB6/670/) (see [issue #414](https://github.com/CSS-Tricks/AnythingSlider/issues/414)).
* [Expanding](http://jsfiddle.net/Mottie/ycUB6/41/) width &amp; height.
* [Vertical Scrolling](http://jsfiddle.net/Mottie/ycUB6/7882/).
* [One image span two slides](http://jsfiddle.net/Mottie/ycUB6/43/).
* [Centering a slider](http://jsfiddle.net/Mottie/ycUB6/44/) (horizontally &amp; vertically; [css from here](http://css-tricks.com/14745-centering-in-the-unknown/)).
* [Centering images inside the slider](http://jsfiddle.net/Mottie/ycUB6/45/) (horizontally &amp; vertically; [css from here](http://css-tricks.com/14745-centering-in-the-unknown/)).
* [Add a timer bar](http://jsfiddle.net/Mottie/ycUB6/46/) (see [issue #402](https://github.com/CSS-Tricks/AnythingSlider/issues/402)).
* [Animating an element from top to bottom](http://jsfiddle.net/Mottie/ycUB6/3259/) (without using the FX extension; see [this question](http://stackoverflow.com/questions/13750169/anythingslider-with-custom-fx-the-fx-object-to-be-inserted-from-the-left-but-l)).

##**Functionality**
* [Basic Albums](http://codepen.io/Mottie/pen/rcvaA) (see [issue #538](https://github.com/CSS-Tricks/AnythingSlider/issues/538)).
* [Activate/Deactive](http://jsfiddle.net/Mottie/ycUB6/47/) (see [issue #85](https://github.com/CSS-Tricks/AnythingSlider/issues/85)).
* [Swipe Support](http://jsfiddle.net/Mottie/ycUB6/48/) - Swipe events using jQuery Mobile ([jQuery Mobile](http://jquerymobile.com/) required for swipe support).
* [Swipe Support](http://jsfiddle.net/Mottie/ycUB6/49/) (non-video) - Use the entire slider window, done without using jQuery Mobile.
* [Swipe](http://jsfiddle.net/Mottie/ycUB6/51/) (non-video) - This is the above demo modified to include the navigation arrows which appear when `navigationSize` is set.
* [Swipe Support for Video](http://jsfiddle.net/Mottie/ycUB6/64/) - This code adds a transparent overlay on the video to allow swipes. Sadly, you can only start the video using the controls at the bottom.
* [Flickr Feed to AnythingSlider](http://jsfiddle.net/Mottie/ycUB6/65/) - Thanks to [Jamy & TheDoc](http://css-tricks.com/forums/discussion/12725/anythingslider-json-flickr-addition-ie-not-joining-the-party).
* Lazy Image Loading - Images in cloned panels are allowed to load, but the other unseen images aren't loaded until the panel comes into view:
  * [image tags](http://jsfiddle.net/Mottie/e1fno4ds/).
  * [image tags & preload next image](http://jsfiddle.net/Mottie/5atkjqt0/).
  * [background images](http://jsfiddle.net/Mottie/mqg9sf4b/).
* [Resizable Accordion](http://jsfiddle.net/Mottie/ycUB6/69/) - Resize AnythingSlider height to match accordion height.
* [Resizable Dropdowns](http://jsfiddle.net/Mottie/ycUB6/70/) - Resize AnythingSlider height with dropdowns inside.
* [Embed a PDF file](http://jsfiddle.net/Mottie/ycUB6/71/) - Using Google Docs Reader & embedding.
* [Toggle Slideshow externally](http://jsfiddle.net/Mottie/ycUB6/72/).
* [Save last page using localStorage](http://jsfiddle.net/Mottie/ycUB6/73/).
* [jqzoom + AnythingSlider](http://jsfiddle.net/Mottie/ycUB6/74/) - You'll need to use this [modified version of jqzoom](https://github.com/Mottie/jqzoom) (see [issue #302](https://github.com/CSS-Tricks/AnythingSlider/issues/302)).
* [Autoplay HTML5 video](http://jsfiddle.net/Mottie/ycUB6/495/) (Don't use the HTML5 autoplay attribute; see [this post](http://css-tricks.com/forums/discussion/19351/anythingslider-html-5-video-autoplay)).
* [Autoplay YouTube iframe](https://jsfiddle.net/Mottie/68L8s0s1/1/).
* [Making subpanels](http://jsfiddle.net/Mottie/ycUB6/5399/) (see [issue #522](https://github.com/CSS-Tricks/AnythingSlider/issues/522)).
* [Make a Vimeo video restart after it completes](http://jsfiddle.net/Mottie/ycUB6/5728/); also autoplay the video ([source](http://stackoverflow.com/q/16530629/145346)).
* [Make a wizard-like entry form](http://jsfiddle.net/Mottie/ycUB6/5750/) (see [issue #543](https://github.com/CSS-Tricks/AnythingSlider/issues/543)).
* [HTML5 video always start from beginning](http://jsfiddle.net/ycUB6/8209/).

##**Navigation**
* [Custom, external navigation controls](http://jsfiddle.net/Mottie/ycUB6/75/).
* [Custom, external navigation controls](http://jsfiddle.net/Mottie/ycUB6/76/) (with updating "cur" class).
* [Custom, external navigation &amp; slideshow controls](http://jsfiddle.net/Mottie/ycUB6/77/).
* [Custom, external navigation with custom hash](http://fiddle.jshell.net/ycUB6/7655/) &amp; [with infiniteSlides:false](http://jsfiddle.net/Mottie/ycUB6/7668/).
* [Moving navigation controls](http://jsfiddle.net/Mottie/ycUB6/78/) using the "appendControlsTo" option.
* [Moving controls and arrows](http://jsfiddle.net/Mottie/ycUB6/79/).
* [One set of arrows controlling multiple sliders](http://jsfiddle.net/Mottie/ycUB6/80/).
* [One set of navigation controlling multiple sliders](http://jsfiddle.net/Mottie/ycUB6/669/) (see [issue #428](https://github.com/CSS-Tricks/AnythingSlider/issues/428)).
* [Add Prev & Next buttons](http://jsfiddle.net/Mottie/ycUB6/81/) with the navigation controls.
* [Fading Thumbnails & tooltips](http://jsfiddle.net/Mottie/ycUB6/82/) (see [issue #255](https://github.com/CSS-Tricks/AnythingSlider/issues/255)).
* Greyscale thumbnails:
  * Using [css](http://jsfiddle.net/Mottie/ycUB6/83/) only.
  * Using the "slideComplete" [callback](http://jsfiddle.net/Mottie/ycUB6/84/) (see [issue #86](https://github.com/CSS-Tricks/AnythingSlider/issues/86)).
* [Hiding the arrow buttons](http://jsfiddle.net/Mottie/ycUB6/667/) when on the first or last slide (updated to show arrow css).
* Custom Hash Tags, using [panel ID](http://jsfiddle.net/Mottie/ycUB6/86/) &amp; [header ID inside the panel](http://jsfiddle.net/Mottie/ycUB6/87/) (prefix added to ID to prevent page jump on hash change) - updated 6/26/12.
* [Navigate using jQuery UI Slider](http://jsfiddle.net/Mottie/ycUB6/88/).
* [Navigate using links inside the slider](http://jsfiddle.net/Mottie/ycUB6/90/) - external links still work.
* [Navigate on hovering over external links](http://jsfiddle.net/Mottie/ycUB6/91/) - using "mousemove" to trigger the change.
* [Navigate on hovering over clickable external links](http://jsfiddle.net/Mottie/58Qmg/5/) - from [this StackOverflow question](http://stackoverflow.com/questions/13258022/anythingslider-hover-on-external-links-mousemove-also-have-ahref-link).
* [Stop tabs from changing slides](http://jsfiddle.net/Mottie/ycUB6/92/) - done by adding `tabindex="-1"` to non-visible focusable elements.
* [Duplicate Navigation at the top](http://jsfiddle.net/ycUB6/1540/) - from [CSS-Tricks forums](http://css-tricks.com/forums/discussion/19841/anythingslider-possible-2-menus).
* [Make the arrows the same height as the window](http://jsfiddle.net/Mottie/ycUB6/2057/).
* [Show preview thumbnails of the next/previous slide when hovering the arrows](http://jsfiddle.net/Mottie/ycUB6/4045/) (also at [codepen](http://codepen.io/Mottie/pen/xLAhe)) - see [this post](http://css-tricks.com/forums/discussion/22191/anythingslider-building-a-bbc-like-navigation) in the CSS-Tricks forums.
* [Add clicky noise to arrows](http://jsfiddle.net/Mottie/ycUB6/4144/).
* [Play multiple sliders sequentially](http://jsfiddle.net/Mottie/ycUB6/4163/).
* [Make slider active when in view](http://jsfiddle.net/ycUB6/7796/) - see [issue #596](https://github.com/CSS-Tricks/AnythingSlider/issues/596).

#**Features**
* Panels are HTML Content (can be anything).
* Change content by scrolling horizontally or vertically, or by cross-fading between slides. New in version 1.8!
* Multiple AnythingSliders allowable per-page.
* Add or remove content, then easily update the slider.
* Themes can be applied to individual sliders.
* Infinite/Continuous sliding (always slides in the direction you are going, even at "last" slide). This can be disabled.
* Show multiple slides within AnythingSlider at once (added version 1.5.14).
* Expand the slider to fit inside of its container (so it now works with full width or any percentage width fluid layouts; added in version 1.5.16).
* Optionally resize each panel (specified per panel in css).
* Optional Next / Previous Panel Arrows.
* Use keyboard navigation or tabs that are built and added dynamically (any number of panels).
* Link to specific slides or go forward or back one slide from static text links - go to <a href="#" id="slide-jump">Slide 4</a> (Quote #2) in second example.
* Each panel has a hashtag (can link directly to specific panels) or use the ID of an element inside the panel.
* Optional custom function for [formatting navigation text](https://github.com/CSS-Tricks/AnythingSlider/wiki/Navigation-Options).
* Auto-playing slideshow (optional feature, can start playing or stopped).
* Pauses slideshow on hover (optional).
* Optionally play the slideshow once through, stopping on the last page.
* Extend the script by binding to custom events.
* Optional FX extension to add animation to panels elements as they scroll into and out of view. See the [demo page](http://css-tricks.github.com/AnythingSlider/demos.html).
* Optional Video extension allows video to pauses playing when not in view and resumes when in view (if files are hosted on the web). This currently works for YouTube, Vimeo and HTML5 video; added in version 1.6.
* Works with jQuery 1.4.2+.

#**Known Problems**

* Adding flash or video into the first or last slide will cause an error in IE8.
 * This problem is due to a problem with jQuery versions 1.5 to 1.6.2 - [bug report](http://bugs.jquery.com/ticket/9587)
 * To get around this problem you have a few options:
     * Don't have an `<object>` in the first or last slide. If using YouTube or Vimeo, switch to the new iframe format.
     * Use jQuery version 1.6.3+ - the error doesn't occur.
     * Set your `infiniteSlides` option to `false` - no slides are cloned.
     * Use `mode:'fade'` - no cloned slides.