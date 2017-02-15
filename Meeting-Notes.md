
## Notes from Feb 14th meeting

* Emily is confirmed for the evening of the 21st but we haven't made as much progress on the frontend as hoped, so we will need to evaluate this in a couple of days.  
* Kevin was able to build on the backend and a full Points API endpoint can now be created from the backend repo, populated with the CIP Points data.  A bit of work is still needed (requirements.txt, readme, etc...) to ensure people can download the backend repo and generate an API.
* Megan created a high-level github issue in the frontend repo for work to be done on the alpha.
* Ed is finishing up a geocoding api that we can use to geocode manually entered data
* Melissa is working on getting set up to contribute to frontend styling



## Notes from Feb 8th meeting

* Emily (from PBOT) will likely attend our Feb 21st meeting.  We would like to have an Alpha running before then.
* Alpha should include two front-end elements (see [alpha specs](https://github.com/hackoregon/transportation/blob/master/alpha.md) for details)
  * A filterable map showing API and other data as layers
  * An input form that allows e.g. Grind and Pave to enter projects using intersections and dates.
* For the back-end, we will be creating three main tables to store points, lines, and polygons and will be using django scripts to move data from the downloaded jsons to the three main tables.
  * Each of the main tables will contain 4 fields
    * daterange: to enable server side date filtering by Postgres
    * data: an object containing all the properties from the json
    * source: the data source
    * geom:  the geometry spec of the feature
  * We probably want to take one or two downloaded Json's all the way through to the API stage to see what obstacles we run into
  * The current importers we're using don't fit this model, we'll need to update them.
  * The django-rest-framework-gis has a GeoFeatureModelSerializer that will create the API for us from the main tables.
a daterange field (to facilitate date filtering on the server), a source field to indiate which API the data came from, a 
* Ed is going to build a geocoder for geocoding e.g. Grind and Pave type data
  
