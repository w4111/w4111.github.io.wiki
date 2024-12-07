Bane Trajkovic (bt2639)
Andrew Yang (asy213)

# PostGIS

## Overview
PostGIS builds upon PostgreSQL by focusing specifically on geospatial data. People who work in the GIS (Geographic Information System) sphere often work with large amounts of spatial data, and require a streamlined way to work with and analyze this data. This is especially difficult to do by default using Postgres, since much of GIS data is in geometric form (i.e. points, lines, polygons) in both 2D and 3D.

PostGIS not only allows for the storage of different types of spatial data, but also allows users to query that data.

In addition, PostGIS allows users to derive specific features of geometric data, such as calculating distances, areas, intersections, and more.

## Alternatives
1. Postgres
- One of the alternatives to PostGIS is using Postgres itself, which can be sufficient in some use cases, especially when the data is basic, and the need to perform complex mathematical operations isn't present. Specifically, Postgres only supports basic data types like floats, which means that it is sufficient for basic information like points and lines in 2D space. However, more complex geometric operations like calculating the area of a polygon, or computing a buffer is significantly more difficult to do without PostGIS, which takes advantage of additional spatial types.
2. 