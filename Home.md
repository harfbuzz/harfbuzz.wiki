Welcome to the harfbuzz wiki!

# HarfBuzz is a text shaping library.

![HarfBuzz](https://harfbuzz.github.io/HarfBuzz.png)

## Community and Development
* [Documentation and homepage](https://harfbuzz.github.io).
* [Download](https://github.com/harfbuzz/harfbuzz/releases).
* [Canonical source code repository](https://github.com/behdad/harfbuzz).
* [Mailing List](http://freedesktop.org/mailman/listinfo/harfbuzz/). Both development and user support discussion. [Archives](http://lists.freedesktop.org/archives/harfbuzz).
* Some of the developers frequent the #harfbuzz channel on the [freenode IRC server](http://freenode.net/).
* To report bugs or submit patches, you can use GitHub [issues](https://github.com/harfbuzz/harfbuzz/issues) and [pull requests](https://github.com/harfbuzz/harfbuzz/pulls).
* [License information](https://github.com/behdad/harfbuzz/blob/master/COPYING).

## History

The current HarfBuzz tree, also known as harfbuzz-ng, is under active development and is what is used in latest versions of Firefox, GNOME, ChromeOS, Chrome, LibreOffice, XeTeX, Android, PlayStation 4, KDE, [Java](https://bugs.openjdk.java.net/browse/JDK-8064530), [Emacs](https://lists.gnu.org/archive/html/emacs-devel/2019-06/msg00123.html) and [Unreal Engine](https://docs.unrealengine.com/en-US/Support/Builds/ReleaseNotes/4_16/index.html) among other places.

The [old HarfBuzz tree](http://cgit.freedesktop.org/harfbuzz.old/), derived from [FreeType](http://freetype.org/), [Pango](http://pango.org/), and [Qt](http://www.trolltech.com/) is not actively developed or maintained, and is buggy. All users are encouraged to switch over to the new HarfBuzz. There are no release tarballs of old HarfBuzz whatsoever.

HarfBuzz is a text shaping engine.  It primarily supports [[OpenType|http://www.microsoft.com/typography/otspec/]], but also [[Apple Advanced Typography|https://developer.apple.com/fonts/TrueType-Reference-Manual/RM06/Chap6AATIntro.html]].
HarfBuzz is used in Android, Chrome, ChromeOS, Firefox, GNOME, GTK+, KDE, LibreOffice, OpenJDK, PlayStation, Qt, XeTeX, and other places.

## Download

For tarball releases of HarfBuzz, look [here](https://github.com/harfbuzz/harfbuzz/releases).  At the same place you will also find Win32 binary bundles that include libharfbuzz DLL, hb-view.exe, hb-shape.exe, and all dependencies. 

The canonical source tree is available on [github](https://github.com/harfbuzz/harfbuzz).

The API that comes with _hb.h_ will not change incompatibly. Other, peripheral, headers are more likely to go through minor modifications, but again, we do our best to never change API in an incompatible way.  We will never break the ABI.

If you are not sure whether Pango or HarfBuzz is right for you, read [this](http://mces.blogspot.in/2009/11/pango-vs-harfbuzz.html).

## Building

See the [build instructions](https://github.com/harfbuzz/harfbuzz/blob/master/BUILD.md).

## Development

To get a better idea of where HarfBuzz stands in the text rendering stack you may want to read [State of Text Rendering](http://behdad.org/text/), though, that document is many years old.  Here are a few presentation slides about HarfBuzz at the Internationalization and Unicode Conference over the years:

   * November 2014, [Unicode, OpenType, and HarfBuzz: Closing the Circle](http://goo.gl/FSIQuC),

   * October 2012, [HarfBuzz, The Free and Open Text Shaping Engine](http://goo.gl/2wSRu),

   * October 2009, [HarfBuzz: the Free and Open Shaping Engine](http://behdad.org/download/Presentations/slippy/harfbuzz_slides.pdf).

Both development and user support discussion around HarfBuzz happens on the [harfbuzz at lists freedesktop org](http://freedesktop.org/mailman/listinfo/harfbuzz/) mailing list.  Some of the developers frequent the #harfbuzz channel on freenode IRC server.  If you write to the mailing list, you are guaranteed to get an answer.  The same is not necessarily true about the IRC channel, or if you write to individual developers.  Feel free to write to the list to tell us how you are using [[HarfBuzz|HarfBuzz]], or how well it has been suiting your project's needs. 

To report bugs or submit patches please use [github](https://github.com/harfbuzz/harfbuzz/) issues and pull-requests.

For a comparison of old vs new HarfBuzz memory consumption see [this](http://goo.gl/woyty). 

See past and upcoming [HarfBuzz Hackfests](https://www.freedesktop.org/wiki/Software/HarfBuzz/Hackfests/)

You can monitor various aspects of the project using the following online services: 

   * The code is replicated on [[GitHub|https://github.com/behdad/harfbuzz]]; pull requests are responded to, 
   * With each commit, all tests are run on [[Travis CI|https://travis-ci.org/behdad/harfbuzz/builds]], 
   * Public API / ABI changes are tracked across releases on [[ABI Tracker|http://abi-laboratory.pro/tracker/timeline/harfbuzz/]], 
   * Extensive testing dashboard run by Jonathan Kew [[here|http://ec2-54-226-13-158.compute-1.amazonaws.com/index.html]],

## ICU LayoutEngine

If your application uses ICU LayoutEngine library, there is a replacement library called _icu-le-hb_ [here](https://github.com/behdad/icu-le-hb) that uses HarfBuzz to provide the ICU [[LayoutEngine|LayoutEngine]] API.  The C++ API is not ABI compatible, but the C API is.  This library has not been tested seriously.  If you use it, please report your experience to the mailing list. 

If you use ICU ParagraphLayout (aka layoutex, aka libiculx), you need to build that against icu-le-hb.  See [here](http://bugs.icu-project.org/trac/ticket/11023) for instructions.

## State of Text Rendering

To get a better idea of where HarfBuzz stands in the text rendering stack read Behdad Esfahbod's [State of Text Rendering](http://behdad.org/text/).

## User Examples

* Akita Noek's [example code](https://github.com/anoek/ex-sdl-cairo-freetype-harfbuzz/) which uses SDL, cairo, freetype, and harfbuzz to do ttf/otf text layout and rendering.

* Alexander Sabourenkov's [fork](https://github.com/lxnt/ex-sdl-freetype-harfbuzz) of 
Akita Noek's example. This version does not use Cairo, glib or ICU. It demonstrates anti-aliased font rasterization rendering directly into 32bpp memory without intermediate FT_Bitmaps.

* Look in the HarfBuzz [util](https://github.com/harfbuzz/harfbuzz/tree/master/util) directory for the source code of the hb-shape, and hb-view utilities.

* [harfbuzz-tutorial](https://github.com/harfbuzz/harfbuzz-tutorial), along with the [walk-though accompanying that](http://booki.flossmanuals.net/text-layout-with-harfbuzz/_draft/_v/1.0/hello-world-example-walkthrough/).

* [harfbuzz-example](https://github.com/tangrams/harfbuzz-example), using Freetype, OpenGL and GLFW.

## User Reference

## Internals Guide

## Internals Reference

## Glossary
* [SFNT](http://en.wikipedia.org/wiki/SFNT) is a font file format used for PostScript, TrueType and OpenType fonts.
* [Uniscribe](http://en.wikipedia.org/wiki/Uniscribe) is the Microsoft Windows implementation of complex text layout.

## Documentation To Do List

* [ICU - International Components for Unicode](http://site.icu-project.org/)
* [Graphite](http://scripts.sil.org/cms/scripts/page.php?site_id=projects&item_id=graphite_home&_sc=1) and http://projects.palaso.org/projects/graphitedev/wiki
* [API Design](http://lists.freedesktop.org/archives/harfbuzz/2009-August/000359.html)
* [Reflections on Building the HarfBuzz Indic Shaper](https://docs.google.com/document/d/1wMPwVNBvsIriamcyBO5aNs7Cdr8lmbwLJ8GmZBAswF4/edit)
* http://cairographics.org/ http://cairographics.org/FAQ/#using_pango
* http://www.pango.org/ http://developer.gnome.org/pango/stable/
* [notes about text processing in Mapnik](http://mapnik.org/news/2012/07/02/gsoc2012-status3/)
* mailing list thread subject: [HarfBuzz] [Intro to HarfBuzz](http://lists.freedesktop.org/archives/harfbuzz/2010-August/000778.html)
* http://www.microsoft.com/typography/AboutFontsOverview.mspx
* http://freetype.org/
* mailing list thread subject: [HarfBuzz] [Features, masks and glyph attribution.](http://lists.freedesktop.org/archives/harfbuzz/2013-January/002863.html)
* mailing list thread subject: [HarfBuzz] [How various HarfBuzz OpenType shapers word (sic)](http://lists.freedesktop.org/archives/harfbuzz/2012-December/002790.html)
* [Robust Vertical Text Layout](http://unicode.org/notes/tn22/RobustVerticalLayout.pdf)
* http://unifont.org/
* 04/19/2013 02:03 PM [HarfBuzz] Fwd: [Announce] New unhinted fonts added (https://code.google.com/p/noto/)


