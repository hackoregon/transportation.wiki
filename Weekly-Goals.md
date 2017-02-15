## Before the Meeting on Feb 21st, 2017.
Emily from PBOT will be visiting

### Frontend
**All of the frontend work still needs to be done!!**

* Landing page shows three layers from different datasets
* User can toggle each layer on/off
* User can click on a feature and view data from that feature

### Web API

Service APIs

```
GET / - list of data files
```

### Backend Jobs

* Create remaining main Django model that will serve the polygon API.
* Create remaining API to serve polygon data.
* Polish backend repo so it contains a complete set of installation instructions that front-end folks can use to develop.



## Before the Transportation Meeting on Feb 14th, 2017.

Create the "easy" parts of the Alpha Spec:

### Frontend

* Landing page shows three layers from different datasets
* User can toggle each layer on/off
* User can click on a feature and view data from that feature

### Web API

Service APIs

```
GET / - list of data files
GET /points - all point data in the database
```

### Backend Jobs

* Create three main Django models that will serve the APIs, one each for points, lines, and polygons.
* Rewrite/Create ingest scripts to transfer data from the stored json files to one of the three main tables.
* Create APIs to serve all data from three main models.



## Before the Transportation Meeting on Feb 7th, 2017.

- Get at least three APIs into the AWS database server, preferably including at least one of each point, line, and polygon feature type.
- Create our own API that can serve the data from the AWS server.
- Create a leaflet app that displays the data.
  - User should be able to draw on the map and trigger a faux saving event
  - We should be able to demonstrate the gaps and inconsistencies in the data