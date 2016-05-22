# Project Specification

## Desired End State

The goal is to create a flexible surface for the city of Alexandria VA. Prefer this as an AutoCad DWG. I have Map 3D, QGIS, and Civil 3D. Also, I'm familiar with GIS processing in MATLAB or via Python.

The end state is to laser print a simplified model of the city.

![intended model](http://i.imgur.com/0o33ORG.jpg)

The final produce would be a vector image file like:

![](https://raw.githubusercontent.com/tbbooher/Alexandria-Contours/51564a80e4bf0ea9a13ee21cbe0b639f815f5fbe/Documentation/FullExample.png)

I would like to print roads or parcels on top like this:

![](https://mir-s3-cdn-cf.behance.net/project_modules/disp/9b2aa742041597.56070f6656412.jpg)

Or to mill the landscape out of wood to look like this:

![](https://s-media-cache-ak0.pinimg.com/236x/7b/a6/31/7ba631393b8817ff076cb8033a98db71.jpg)

Without an expert, I would try to accomplish this by
* Pulling in the contours from the city (not the 2' contours)
* Creating the border from the border shapefile
* Define the surface
* Simplify the TIN to something reasonable
* Create DWG contours based on desired intervals
* Bring the DWG into Adobe Illustrator and prepare the contours for printing

## Data Sources

I've tried to put the shapefiles in the Data directory in this repository, but everything I have is available on [the Alexandria GIS page](https://www.alexandriava.gov/gis/info/default.aspx?id=85234#GISOpenDataPortal) any other data source might be useful. The [Open data portal](http://data.alexgis.opendata.arcgis.com/) is particularly helpful but the [big download](http://www3.alexandriava.gov/data/GIS/) also has a lot of useful information.