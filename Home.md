This is a fork of the [openstreetmap-carto](https://github.com/gravitystorm/openstreetmap-carto) project, which is the de facto standard map used for displaying OpenStreetMap data. I have some personal peeves with that project (mostly about some things not being rendered, which leave 'holes' in the map). That's why I created this fork.

## Changes from Carto
### Added things which were missing
### Changes to what and at what zoom things are rendered
#### No rendering of stolperstein at lower zooms (z<19)
A neighbourhood in a city I often update in OpenStreetMap looked like a graveyard, so I've removed rendering of stolpersteins at zooms lower than 19.
carto | fork
:----:|:----:|
![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/stolperstein-carto.png) | ![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/stolperstein-fork.png)
### Style changes