### Geospatial search

We search in two dimensions:

```
x — the number of assignees working on the project
y — the number of tasks in the project
```

*Euclid* is our distance function.

Geospatial search feature is not default for Cayley. So we had to create it on our own.

To make it efficient, we used *Gizmo* — Cayley's native querying language. Gizmo code for the spatial query is used it to talk to Cayley Gizmo API using Python.

### Spatial query modules:
1. [Gizmo](https://github.com/fenchelfen/gantt-cayley/blob/master/spatial_query.js)
2. [Python](https://github.com/fenchelfen/gantt-cayley/blob/master/spatial_query.py)

This module can be used in the following way: `python spatial_query.py 5 2` where the arguments characterize the project under consideration.

The output in this case will be top 5 closest projects:

```
200 OK
[
    {
        "assignees": 2,
        "project": "project/158",
        "tasks": 10
    },
    {
        "assignees": 2,
        "project": "project/409",
        "tasks": 10
    },
    {
        "assignees": 2,
        "project": "project/567",
        "tasks": 10
    },
    {
        "assignees": 2,
        "project": "project/742",
        "tasks": 10
    },
    {
        "assignees": 2,
        "project": "project/538",
        "tasks": 10
    }
]
```
