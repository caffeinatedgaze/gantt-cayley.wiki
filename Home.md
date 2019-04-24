### Welcome to the gantt-cayley wiki!

Here we describe main points of what our software can do.

It's powered by [Flask](http://flask.pocoo.org/) and uses typical [freebase RDF schema](https://developers.google.com/freebase/) as a data store. To query those quads, we use [Cayley](https://github.com/cayleygraph/cayley) graph database API running on top of [PostgreSQL](https://www.postgresql.org/).

We have three major components in there:

1. [Flask frontend](https://github.com/fenchelfen/gantt-cayley/wiki/Flask-and-Plotly) that allows logged-in users to view their group's gantt charts.
2. [Cayley database driver](https://github.com/fenchelfen/gantt-cayley/wiki/Cayley-Database-Driver) is a self-sufficient module that is built on top of [Pyley](https://github.com/ziyasal/pyley) and provides a list of essential functions which are specific to the schema of our quads.
3. [Geospatial search](https://github.com/fenchelfen/gantt-cayley/wiki/Geospatial-search) — essentially, this is a file written in Gizmo, we use this file to query Cayley's Gizmo API by means of a post requests. Plotting is made using Plotly. 