PostGIS
=======
type: draft
NOT posted: 2013-01-01

To create a PostGIS database the PostGIS extension first needs to be enabled for the database. This can be done with the following command:

    postgis=# CREATE EXTENSION postgis;

That's some text with a footnote.[^1]

Verify that the extension is installed for the database by using the following meta-command: 

    \postgis=# \dx

You should see something like:

                                     List of installed extensions
  Name   | Version |   Schema   |                             Description                             
---------+---------+------------+---------------------------------------------------------------------
 plpgsql | 1.0     | pg_catalog | PL/pgSQL procedural language
 postgis | 2.0.1   | public     | PostGIS geometry, geography, and raster spatial types and functions
(2 rows)


You should also be able to check the PostGIS version using

    postgis=# SELECT postgis_full_version();

Text. 

Insert values

    INSERT INTO roads (name, geom) VALUES ('Test road', ST_SetSRID(ST_GeometryFromText('POLYGON((0 0, 2 2, 1 1, 0 0))'), 4326));

Write about how to convert a (or several) Shapefile into PostGIS and do some analysis on that shapefile. 

    > shp2pgsql -s 4326 -D -I -S roads.shp roads | psql demo 

* -s is for the coordinate reference system
* -D use Postgres dump format (faster than inserts)
* -I create spatial (GIST) index after loading
* -S generate simple geometries (e.g. line instead of multiline)

Can also use "ogc2ogr" program 

(From slides, see below)

Slides 

http://www.slideshare.net/mleslie/introduction-to-postgis

[^1]: And that's the footnote.