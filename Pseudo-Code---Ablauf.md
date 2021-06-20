* Raster the whole data extend

For each raster cell:

> * Draw a grid
> * Compute trajectory for each animal
> * Convert Trajectory to "Chess String"
> * Use EDR on all Chess Strings in a cell

* Find Corridors

* Check for same Chess Strings
* Find similarly moving Boars

* Check for Animals with low EDRs

----------------------------------------------------------------------------

**Draw a raster**

library(sp)

library(rgdal)
library(raster)
library(plyr)

# load your points
points <- readOGR("points.shp", "points")

# create a blank raster that has the same extent as the points layer
r <- raster(ext=extent(points))

# set the resolution of the raster to the size of the cell you want
res(r) <- 1000

# use the count function from the plyr package
re <- extract(r, y, fun='count')

# add raster coordinate info to column

----------------------------------------------------------------------------

**Draw a grid per raster cell**

Same process as above

----------------------------------------------------------------------------
Dataframe with raster and grid coordinates in two separate columns per animal location
Find optimal grid size
Sort by time, animal ID

New dataframe

* a1¦Ueli¦A1,A2,B3...

**Similarly moving animals:**

* Overview EDR package

**Corridors:**

* Count of unique animals per grid cell(s)




