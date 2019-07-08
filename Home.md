Welcome to the harfbuzz wiki!

# HarfBuzz is a text shaping library.

![HarfBuzz](http://www.freedesktop.org/wiki/Software/HarfBuzz/HarfBuzz.png)

## Community and Development
* [Documentation](https://harfbuzz.github.io)
* [Homepage](http://harfbuzz.org/)
* [Download](http://www.freedesktop.org/software/harfbuzz/release/).
* [Canonical source code repository](http://cgit.freedesktop.org/harfbuzz/). Also available at [github](https://github.com/behdad/harfbuzz).
* [Mailing List](http://freedesktop.org/mailman/listinfo/harfbuzz/). Both development and user support discussion. [Archives](http://lists.freedesktop.org/archives/harfbuzz).
* Some of the developers frequent the #harfbuzz channel on the [freenode IRC server](http://freenode.net/).
* To report bugs or submit patches, you can either use [bugzilla](https://bugs.freedesktop.org/enter_bug.cgi?product=HarfBuzz), or the mailing list. Bugzilla is preferred, since we can track the issue until it's fixed.
* [License information](https://github.com/behdad/harfbuzz/blob/master/COPYING).
* See past and upcoming [Hackfests](http://www.freedesktop.org/wiki/Software/HarfBuzz/Hackfests).
* Documentation is currently in the [github wiki](https://github.com/behdad/harfbuzz/wiki/Home/). Please contribute!

## History

The current HarfBuzz tree, also known as harfbuzz-ng, is under active development and is what is used in latest versions of Firefox, GNOME, ChromeOS, Chrome, LibreOffice, XeTeX, Android, PlayStation 4, KDE, [Java](https://bugs.openjdk.java.net/browse/JDK-8064530) and [Emacs](https://lists.gnu.org/archive/html/emacs-devel/2019-06/msg00123.html) among other places.

The [old HarfBuzz tree](http://cgit.freedesktop.org/harfbuzz.old/), derived from [FreeType](http://freetype.org/), [Pango](http://pango.org/), and [Qt](http://www.trolltech.com/) is not actively developed or maintained, and is buggy. All users are encouraged to switch over to the new HarfBuzz. There are no release tarballs of old HarfBuzz whatsoever.

## State of Text Rendering

To get a better idea of where HarfBuzz stands in the text rendering stack read Behdad Esfahbod's [State of Text Rendering](http://behdad.org/text/).

## User Examples

* Akita Noek's [example code](https://github.com/anoek/ex-sdl-cairo-freetype-harfbuzz/) which uses SDL, cairo, freetype, and harfbuzz to do ttf/otf text layout and rendering.

* Alexander Sabourenkov's [fork](https://github.com/lxnt/ex-sdl-freetype-harfbuzz) of 
Akita Noek's example. This version does not use Cairo, glib or ICU. It demonstrates anti-aliased font rasterization rendering directly into 32bpp memory without intermediate FT_Bitmaps.

* Look in the HarfBuzz [util](https://github.com/behdad/harfbuzz/tree/master/util) directory for the source code of the hb-shape, and hb-view utilities.

* [harfbuzz-tutorial](https://github.com/behdad/harfbuzz-tutorial), along with the [walkthough accompanying that](http://booki.flossmanuals.net/text-layout-with-harfbuzz/_draft/_v/1.0/hello-world-example-walkthrough/).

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