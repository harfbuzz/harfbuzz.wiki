[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

# HarfBuzz, the text shaping library

![HarfBuzz](https://harfbuzz.github.io/HarfBuzz.png)

HarfBuzz is a text shaping engine. It primarily supports [OpenType](http://www.microsoft.com/typography/otspec/), but also [Apple Advanced Typography](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM06/Chap6AATIntro.html).

The current HarfBuzz tree, used to be also known as harfbuzz-ng, is under active development and is what is directly used in Firefox, Chrome, LibreOffice, XeTeX, Minikin/Android/Flutter, PlayStation, Qt/KDE, GTK+/Gnome, Java, Emacs and Unreal Engine among many other places directly or indirectly.

The [old HarfBuzz tree](http://github.com/harfbuzz/harfbuzz-old), derived from [FreeType](http://freetype.org/), [Pango](http://pango.org/), and [Qt](http://www.trolltech.com/) is *not* actively developed or maintained, and is buggy. All users are encouraged to switch over to the new HarfBuzz. There are no release tarballs of old HarfBuzz whatsoever.

For tarball releases of HarfBuzz, look [here](https://github.com/harfbuzz/harfbuzz/releases).  At the same place you will also find Win32 binary bundles that include libharfbuzz DLL, hb-shape.exe, and all dependencies.

If you are not sure whether Pango or HarfBuzz is right for you, read [this](http://mces.blogspot.in/2009/11/pango-vs-harfbuzz.html).

## API/ABI guarantee

The API that comes with `hb.h` will *not* change incompatibly. Other, peripheral, headers are more likely to go through minor modifications, but again, we do our best to never change API in an incompatible way.  We will *never* break the ABI.

## Building

See the [build instructions](https://github.com/harfbuzz/harfbuzz/blob/master/BUILD.md).

## Community and Development
* [Documentation](https://harfbuzz.github.io).
* [Download](https://github.com/harfbuzz/harfbuzz/releases).
* [Canonical source code repository](https://github.com/behdad/harfbuzz).
* [Mailing List](http://freedesktop.org/mailman/listinfo/harfbuzz/). Both development and user support discussion. [Archives](http://lists.freedesktop.org/archives/harfbuzz).
* Some of the developers frequent the #harfbuzz channel on the [freenode IRC server](http://freenode.net/).
* To report bugs or submit patches, you can use GitHub [issues](https://github.com/harfbuzz/harfbuzz/issues) and [pull requests](https://github.com/harfbuzz/harfbuzz/pulls).
* [License information](https://github.com/behdad/harfbuzz/blob/master/COPYING).

## Development

To get a better idea of where HarfBuzz stands in the text rendering stack you may want to read [State of Text Rendering](http://behdad.org/text/), though, that document is many years old.  Here are a few presentation slides about HarfBuzz at the Internationalization and Unicode Conference over the years:
* November 2014, [Unicode, OpenType, and HarfBuzz: Closing the Circle](http://goo.gl/FSIQuC),
* October 2012, [HarfBuzz, The Free and Open Text Shaping Engine](http://goo.gl/2wSRu),
* October 2009, [HarfBuzz: the Free and Open Shaping Engine](http://behdad.org/download/Presentations/slippy/harfbuzz_slides.pdf).

Both development and user support discussion around HarfBuzz happens on the [issue tracker](https://github.com/harfbuzz/harfbuzz/issues). Some old discussions can be found on the [harfbuzz at lists freedesktop org](http://freedesktop.org/mailman/listinfo/harfbuzz/) mailing list.  Some of the developers frequent the #harfbuzz channel on freenode IRC server.  If you write to the mailing list, you should get an answer, though the issue tracker is preferable.  The same is not necessarily true about the IRC channel, or if you write to individual developers.  Feel free to write to the list to tell us how you are using HarfBuzz, or how well it has been suiting your project's needs. 

To report bugs or submit patches please use [github](https://github.com/harfbuzz/harfbuzz/) issues and pull-requests.

For a comparison of old vs new HarfBuzz memory consumption see [this](http://goo.gl/woyty). 

You can monitor various aspects of the project using the following online services: 

* The code is replicated on [GitHub](https://github.com/harfbuzz/harfbuzz); pull requests are responded to, 
* With each commit, all tests are run on [Travis CI](https://travis-ci.org/harfbuzz/harfbuzz/builds), 
* Public API / ABI changes are tracked across releases on [ABI Tracker](http://abi-laboratory.pro/tracker/timeline/harfbuzz/), 
* Extensive testing dashboard run by Jonathan Kew [here](http://ec2-54-226-13-158.compute-1.amazonaws.com/index.html),

## History

HarfBuzz (حرف‌باز) is _my_ (Behdad Esfahbod) Persian translation of "[[OpenType|http://www.microsoft.com/typography/otspec/]]", transliterated using the Latin script. It sports a second meaning, but that ain't translatable. 

Background: Originally there was this font format called TrueType.  People and companies started calling their type engines all things ending in Type: FreeType, CoolType, ClearType, etc.  And then came OpenType, which is the successor of TrueType.  So, for my OpenType implementation, I decided to stick with the concept but use the Persian translation.  Which is fitting given that Persian is written in the Arabic script, and OpenType is an extension of TrueType that adds support for complex script rendering, and HarfBuzz is an implementation of OpenType complex text shaping.

[More on the Wikipedia entry for HarfBuzz](https://en.wikipedia.org/wiki/HarfBuzz)

## Hackfests

Major HarfBuzz development, specially the South / South-East Asian shaper, has happened in HarfBuzz Hackfests, intense week-long pair-programming hackathons between Behdad Esfahbod and Jonathan Kew.  We have found that these intense hacking events are a very productive way to develop HarfBuzz, and as such looking to continue them.  Here's a timeline: 

* May 2016, Mozilla London.  Updated to Unicode 9.0, update Universal Shaping Engine to latest draft spec from Microsoft, and fixed various bugs,
* December 2015, Mozilla London.  Updated Indic shaper to Unicode 8.0 and fixed various bugs,
* July 2015, Mozilla London.  Implemented Win10-style Universal Shaping Engine and various fixes and improvements,
* **Udupi HarfBuzz Hackfest** October 2013, Mozilla Paris / Google Paris.  Implemented Win8.1-style Javanese / Buginese shaping, and fixed various bugs, 
* **Ngapi HarfBuzz Hackfest** February 2013, Google London / Mozilla London.  Implemented Win8-style Myanmar shaping, and Tai Tham, Cham, and New Tai Lue shaping, and fixed various bugs.  Read full [report](http://lists.freedesktop.org/archives/harfbuzz/2013-February/002936.html), 
* **HarfBuzz "All-You-Can-Eat-Sushi" Hackfest** November 2012, Mozilla Vancouver.  Mostly fixed shaping with tricky / old / broken fonts for Sinhala, Khmer, and Thai, and started introspection APIs, 
* **Lemongrass HarfBuzz Hackfest** July 2012, Mozilla Toronto.  Further streamlines support for main Indic scripts and moved east-ward, adding support for Khmer.  Read full [report](http://lists.freedesktop.org/archives/harfbuzz/2012-July/thread.html#2138), 
* **HarfBuzz Massala Hackfest** May 2012, Google Zurich.  Serious work on the Indic shaper was started and a major milestone reached by the end of the week.  Read full [report](http://lists.freedesktop.org/archives/harfbuzz/2012-May/001972.html), 
* May 2010, Reading, UK, 
* October 2009, Mozilla Toronto.  Read full [report](http://mces.blogspot.ca/2009/11/harfbuzz-hackfest.html), 
Before these hackfests, there were other gatherings under the umbrella of TextLayout summits.

## ICU LayoutEngine

If your application uses ICU LayoutEngine library, there is a replacement library called _icu-le-hb_ [here](https://github.com/harfbuzz/icu-le-hb) that uses HarfBuzz to provide the ICU LayoutEngine API.  The C++ API is not ABI compatible, but the C API is.  This library has not been tested seriously.  If you use it, please report your experience to the mailing list. 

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

* [harfbuzz.js demo](harfbuzz.github.io/harfbuzzjs/], how to use [harfbuzz.js](harfbuzz.github.io/harfbuzzjs/)

* [crowbar](http://corvelsoftware.co.uk/crowbar/), how harfbuzz shapes step by step, [source](https://github.com/simoncozens/crowbar/)

* [Rana Kufi](https://alif-type.github.io/rana-kufi/)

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
