# GeoToad - Version 3.30.0 #

## Table of Contents: ##
  * [GeoToad now lives on GitHub.](#geotoad-now-lives-on-github)
  * [Important News](#important-news)
    * [Work in Progress](#work-in-progress)
  * [What is it?](#what-is-it)

## GeoToad now lives on GitHub. ##
  * `git clone https://github.com/steve8x8/geotoad`
  * There will be no new Google Drive downloads but the old ones will stay functional as long as possible.
  * [All versions](https://goo.gl/rZrZKB)
  * Use https://github.com/steve8x8/geotoad/releases/

## Important News ##
  * Vitor Galvao has added [HomeBrew support](https://github.com/vitorgalvao/homebrew-geotoad)
  * For now, there is no Windows installer anymore (install Ruby >= 2.1, and use the tarball instead).
  * Ruby < 2.0 is considered obsolete and will cause warnings or even errors.
  * TLSv1 is no longer accepted, TLSv1_2 is required.
  * It is required (for Windows users at least) to install a root certificate chain for HTTPS to work properly (see manual page).
  * Watch the [CurrentVersion wiki page](CurrentVersion) for news about releases!

### Work in Progress ###
  * Work in Progress will be infrequently uploaded [here](http://geotoad.faehrwiese.selfhost.me/work-in-progress/).
  * The __`patches`__ contain only the distributable part of my own patches.
  * There may be __`pmopatches`__ some day (when I have found out how to not offend GC and PM-owners).

---

> Amphibians are fun -- but amphibians with a GPS unit are out of this world.
[](geotoad.jpeg)

## What is it? ##

GeoToad is a tool for serious [geocachers](http://www.geocaching.com). It lets you make advanced queries to find the perfect caches to hit on your day out, and export them to any imaginable format. Here is what it can do:

  * On-demand queries for geocaches based on many different constraints: query type, distance, difficulty, terrain, fav factor, size, type, unfound, trackables, cache age, last found date, title, description, found by, cache creator, attributes.
  * Outputs cache listing and details to HTML, GPX, CSV, VCF, Text, Ozi, MXF, Tiger, GPSPoint, etc.
  * Integrated with [GPSBabel](http://www.gpsbabel.org/) to output to [Google Earth](http://earth.google.com/) (KML), and dozens of other formats.
  * Optional automatic waypoint names like `"TheBookOfMozilla"` instead of `"GCABE4"`
  * Runs on Windows, Mac OS X, Linux, and other UNIX flavors!
  * It's OpenSource!

GeoToad has been around since 2002, and is written using the [Ruby Programming Language](http://www.ruby-lang.org/). We're looking for new people to join in and help develop, debug, and maintain the code. Patches welcome!

~~Screenshot (of an older version)~~
![](http://geotoad.googlecode.com/files/geotoad-3.14.1-Mac.png)
