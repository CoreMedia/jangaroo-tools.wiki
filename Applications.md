# Jangaroo Applications

To give you an impression of what you can achieve with Jangaroo, here is a
list of some publicly available Jangaroo demos and applications.

## Flash Lines

[![](http://www.jangaroo.net/contentblob/2724/lines+teaser+pic/data)](http://www.jangaroo.net/files/examples/flash/lines/)
An example of how to use Jangaroo to run a Flash demo
without a Flash plugin.

The AS3 source code is compiled to JavaScript with the Jangaroo AS3 to JS
compiler, using the
[Jangaroo Flash API re-implementation](https://github.com/CoreMedia/jangaroo-libs/tree/master/jooflash)
which implements a large subset of the Flash API,
drawing into a [HTML5 canvas](http://en.wikipedia.org/wiki/Canvas_element).
With only a few lines of JavaScript, that code is loaded and run in any
moderately modern browser (i.e. not IE < 9).

If your browser has a Flash plugin, you can see the original demo running in a
Flash player at the right side. Don't they look like twins?

  * [Run](http://www.jangaroo.net/files/examples/flash/lines/) the demo (with Internet Explorer, you need version 9).
  * View the [source on github](https://github.com/fwienber/flash-lines).

## Flixel Games

[![](http://www.jangaroo.net/contentblob/2728/flx+invaders+picture/data)](http://www.jangaroo.net/files/examples/flash/flxinvaders/)
The Open Source framework
[flixel](http://www.flixel.org/) is great for building 2D Flash games and
comes with several demo games. We grabbed the source and recompiled it with
the Jangaroo compiler, again using the Jangaroo Flash re-implementation. Then,
we cross-compiled three different flixel games: The demos
[Flx Invaders](http://www.jangaroo.net/files/examples/flash/flxinvaders/) and
[FlxTeroids](http://www.jangaroo.net/files/examples/flash/flxteroids/) as well
as the complete game
[MODE](http://www.jangaroo.net/files/examples/flash/mode/), and the tutorial
platformer [Jumper](http://www.jangaroo.net/files/examples/flash/jumper/),
including visual effects and sound.
[![](http://www.jangaroo.net/contentblob/2818/flxteroids+picture/data)](http://www.jangaroo.net/files/examples/flash/flxteroids/)

This means the games now run as HTML5 applications in every modern browser,
without a Flash plugin! Safari mobile (iPhone, iPad, iPod) works too, but very
slowly, and so far, the games can only be controlled by keys, so you cannot
actually play.
[![](http://www.jangaroo.net/contentblob/2820/MODE+picture/data)](http://www.jangaroo.net/files/examples/flash/mode/)

  * Run the games (with Internet Explorer, you need version 9) by clicking on the screen shots.
  * View the source on github: [Jangaroo flixel](https://github.com/fwienber/flixel/tree/beta), [Jangaroo Flx-Invaders](https://github.com/fwienber/Flx-Invaders), [Jangaroo FlxTeroids](https://github.com/fwienber/FlxTeroids), [Jangaroo MODE](https://github.com/fwienber/Mode), [Jangaroo Jumper](https://github.com/fwienber/jumper).
  * [![](http://www.jangaroo.net/linkableblob/2852/data/jumper-image-data)](http://www.jangaroo.net/files/examples/flash/jumper/)**Note:** The source code has only been slightly adapted from Adam Atomic's original implementation for a few workarounds.

## Box2D

[![](http://www.jangaroo.net/linkableblob/2720/thumbnail/ignored-thumbnail)](http://www.jangaroo.net/files/examples/flash/box2d/)
The original [Box2DFlash](http://www.box2dflash.org/) framework and example code recompiled
with the Jangaroo AS3 to JS compiler, using a
[Jangaroo Flash API re-implementation](http://repo2.maven.org/maven2/net/jangaroo/jooflash) which
implements Flash drawing using a [HTML5 canvas](http://en.wikipedia.org/wiki/Canvas_element).

This means it runs in every modern browser (for Microsoft Internet Explorer,
you need version 9). Safari mobile (iPhone, iPad, iPod) works also, but the
demos do not yet support touch events, so only the falling 'Ragdolls' can be
viewed.

  * [Run](http://www.jangaroo.net/files/examples/flash/box2d/) the demo
    (with Internet Explorer, you need version 9).
  * View the [source on github](https://github.com/jangaroo/Box2DFlashAS3).

## BunnyMark

[![](http://www.jangaroo.net/linkableblob/2850/data/bunnymark-image-
data)](http://blog.iainlobb.com/2011/02/bunnymark-compiled-from-actionscript-
to.html)The Flash game benchmarks
[BunnyMark](http://blog.iainlobb.com/2010/11/display-list-vs-blitting-results.html) and
[BunnyLandMark](http://blog.iainlobb.com/2010/11/bunnylandmark-new-flash-game-benchmark.html)
compare different rendering strategies. After a few minor
fixes in jooflash and creating a Maven POM, the project could be compiled and
built with Jangaroo, resulting in a HTML5 version of the benchmark. Read more about
[BunnyMark and Jangaroo in Iain Lobb's Blog](http://blog.iainlobb.com/2011/02/bunnymark-compiled-from-actionscript-to.html).
You find all links to running demos and the source code there.

## Jangaron - Jangaroo Tron Lightcycle Game

[![](http://www.jangaroo.net/contentblob/2126/jangaron-lightcycle/data)](http://www.jangaron.net/)
Definitely the largest Jangaroo
application outside CoreMedia is the free Web game Jangaron, a 3D remake of
the Tron Lightcycle Game. The game is completely written in Jangaroo, besides
one ActionScript class that allows access to the Flash Sound object from
Jangaroo (in the experimental version, it even uses HTML5 Audio). As all
Jangaroo applications, it runs in all major browsers, even in older IE
versions.

  * Read more about Jangaron in its [blog](http://jangaron.blogspot.com/).
  * [Play the game](http://www.jangaron.net/) (we recommend the
    [latest stable version](http://www.jangaron.net/jangaron0.6/jangaron.html) or the
    [experimental version](http://www.jangaron.net/jangaron0.7/jangaron.html), which
    always uses the latest Jangaroo version).
