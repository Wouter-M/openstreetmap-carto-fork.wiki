This is a fork of the [openstreetmap-carto](https://github.com/gravitystorm/openstreetmap-carto) project, which is the de facto standard map used for displaying OpenStreetMap data. I have some personal peeves with that project (mostly about some things not being rendered, which leave 'holes' in the map). That's why I created this fork.

## Changes from Carto
### Style changes
#### Buildings and house numbers
At lower zoom levels, I have decided to not render the building borders and house numbers. This gives the map at these zoom levels a less busy and more serene look. 
carto | fork
:----:|:----:|
![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/buildings-carto.png) | ![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/buildings-fork.png)
![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/housenrs-carto.png) | ![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/housenrs-fork.png)

#### Pedestrian roads and areas
Similarly to buildings, I have decided to remove the borders around pedestrian areas and roads. I found the border color on pedestrian roads and areas to be to dark. 
carto | fork
:----:|:----:|
![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/pedestrian-carto.png) | ![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/pedestrian-fork.png)



### Added things which were missing
#### Shrubbery
I have added rendering for the `natural=shrubbery` tag.
carto | fork
:----:|:----:|
![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/shrubbery2-carto.png) | ![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/shrubbery2-fork.png)

#### Planters
Also added rendering for `man_made=planter`. The rendering is similar to `landuse=flowerbed`, but with a border around it.
carto | fork
:----:|:----:|
![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/planter-carto.png) | ![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/planter-fork.png)

#### Busways
It is unfortunate that `highway=busway` is still not rendered in Carto. Admittedly, it is difficult to find a good rendering, but something is better than nothing. I have decided to render them as service roads with a dashed blue line in it. It's the same color blue that is used for the bus_stop nodes.
carto | fork
:----:|:----:|
![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/busway-carto.png) | ![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/busway-fork.png)

### Changes to what and at what zoom things are rendered
#### No rendering of stolperstein at lower zooms (z<19)
A neighbourhood in a city I often update in OpenStreetMap looked like a graveyard, so I've removed rendering of stolpersteins at zooms lower than 19.
carto | fork
:----:|:----:|
![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/stolperstein-carto.png) | ![](https://the-wouter-osm.s3.eu-west-1.amazonaws.com/stolperstein-fork.png)
