This document is Work In Progress and likely to change as the project develops.

## Database Schema
The initial schema we have developed looks like this:
![screenshot_2019-02-07_16-59-12](https://user-images.githubusercontent.com/725219/52428386-bc8b9b80-2af9-11e9-9101-d461bdb63456.png)

The tables are described as follows:

#### BaseLayer
This table holds a list of Baselayers that all Maps may reference.
The fields are defined in the web-api code with comments that explain what they are for, so rather than re-describe each field again here I have just pasted the definitions from the web-api code for now:
~~~~
        public long BaseLayerId { get; set; }   //Unique BaseLayer ID
        public string Name { get; set; }        //Unique BaseLayer Name
        public string MetadataUrl { get; set; } //could be used for BaseLayer attribution?
        public string Type { get; set; }        //the type of layer, e.g. OSM, Bing, Tile etc.
        public string Url { get; set; }         //the source Url for the layer
~~~~

#### MapInstance
This table holds the list of available Maps. Each Map record consists of the following fields which are defined in the web-api as:
~~~~
        public long MapInstanceId { get; set; }     //Unique Map Instance ID
        public string Name { get; set; }            //Map name
        public string Description { get; set; }     //Map description (may contain HTML)
        public string MapCentre { get; set; }       //Initial Map Centre in EPSG:4326, e.g. [-3.5,52.25]
        public int MapZoom { get; set; }            //Initial Zoom Level 1-22
        public string BaseLayerList { get; set; }   //Comma separated list of (either BaseLayerIds or Names)
        public string VisibleBaseLayer { get; set; }//which BaseLayer is initially visible? (either BaseLayerId or Name)
~~~~
We chose to hold a list of baselayers in 'BaseLayerList' (which can be BaseLayerIds or Names) rather than hold the baselayers of each map in a child table, so that the baselayer definitions could be re-used across multiple maps without having to re-specify them over and over again. We also specify which 'VisibleBaseLayer' is visible by default (by Name or by BaseLayerId).

#### LayerGroup
This table holds the list of Layer Groups.
~~~~
        public long LayerGroupId { get; set; }   //Unique LayerGroup ID
        public string Name { get; set; }         //Layer Group Name
        public string Description { get; set; }  //Short Descriptive text about the LayerGroup (can contain HTML)
        public long Order { get; set; }           //Initial Order for the Layer Group

        //foreign keys
        public long MapInstanceId { get; set; }  //Which MapInstance do I belong to?
~~~~

#### Layer
This is the list of Layers which belong to LayerGroups. Some layers can be further placed into a SubLayerGroup if this field is not null.
~~~~
        public long LayerId { get; set; }         //Unique Layer ID
        public string Name { get; set; }         //Short Descriptive text about the layer (can contain HTML)
        public string MetadataDescription { get; set; } //(?) Icon after Layer Name to external page (hover text)
        public string MetadataUrl { get; set; }   //(?) Icon after Layer Name to external page (link URL)
        public string DownloadURL {get; set; }    //Link to download the dataset
        public string SubLayerGroup { get; set; } //Optional sub group to be grouped in or NULL
        public string Type { get; set; }          //Layer Source type e.g. WMS WMTS Tile etc.
        public string Url { get; set; }           //Base Url not including filter params
        public string LayerName { get; set; }     //WMS or WMTS layer name
        public string StyleName { get; set; }     //WMS or WMTS style name
        public long LayerOrder { get; set; }      //Initial Order within the Layer Group (or SubLayerGroup)
        public Boolean LayerVisible { get; set; } //Initial Visibility
        [Range(0.0f,1.0f)]
        public float LayerOpacity { get; set; }   //Initial Opacity
        public string LayerCentre { get; set; }   //Layer specific Centre in EPSG:4326, e.g. [-3.5,52.25]
        public int LayerZoom { get; set; }        //Layer specific Zoom Level 1-22

        //foreign keys
        public long LayerGroupId { get; set; }    //which LayerGroup am I in?
~~~~

#### Filter
This is all still open to much discussion, but initially we have defined filters as follows:
~~~~
        public long FilterId { get; set; }          //Unique Filter ID
        public string Name { get; set; }            //Filter Name
        public string Description { get; set; }     //Short Descriptive text about the filter (can contain HTML)
        public string MetadataUrl { get; set; }     //(?) icon to page with more info about the filter? 
        public string Type { get; set; }            //could be one of 'Lookup' (as in select box),'LookupMulti' (multi select box),'Date','Boolean','text'
        public string Attribute { get; set; }       //name of the WMS attribute to send
        public string LookupCategory { get; set; }  //name of the Filter Category to lookup
        public Boolean IsComplex { get; set; }      //is this complex filter, using SQL view viewparams instead of OGC?
         
        //foreign keys
        public long LayerId { get; set; }           //which Layer do I belong to?
~~~~
We think it might work like this:

The 'Attribute' field is what needs to be sent to Geoserver in the query for the map, e.g. 'species='.

'Type' selects which kind of filter is presented in the user interface, so 'Date' would be a date picker, 'Boolean' would be a check box returning 'true' or 'false', and 'Text' is a text box for any text. The other two, 'Lookup' and 'LookupMulti' provide the user with a choice of items in a select box or multi-select box respectively.

Values for 'Date', 'Boolean' and 'Text' are sent as a WMS parameter defined by the 'Attribute' field to the Geoserver, either as an OGC XML query (simple filters) or as a SQL VIEW query (complex filters) .

If the Type is 'Lookup' or LookupMulti', then the Map will perform a query to the web-api URL '/api/Lookup/{LookupCategory}' with the value of the 'LookupCategory' field. The API will return an array of JSON objects, each containing a 'code' and 'name' properties. The code(s) (single select or multi select) are valid values that should be sent as a WMS parameter(s) defined by the 'Attribute' field to the Geoserver, either as an OGC XML query (simple filters) or as a SQL VIEW query (complex filters) .

Here is an example of a typical 'Filter' entry in the database:
~~~~
 'Name' = 'MyFilter'
 'Description' = "My Example Filer" 
 'Type' = 'Lookup'
 'Attribute' = 'species'
 'LookupCategory' = 'Species'.
~~~~
We use the 'LookupCategory' value to query the web-api for a list of code and name properties to populate a drop down list box in the UI.

A call to '/api/Lookup/Species will be given a list (in JSON):
~~~~
[
    {
      "lookupId": 1,
      "code": "SP0",
      "name": "Species 0",
      "lookupCategory": "Species"
    },
    {
      "lookupId": 2,
      "code": "SP1",
      "name": "Species 1",
      "lookupCategory": "Species"
    },
    {
      "lookupId": 3,
      "code": "SP2",
      "name": "Species 2",
      "lookupCategory": "Species"
    },
    {
      "lookupId": 4,
      "code": "SP3",
      "name": "Species 3",
      "lookupCategory": "Species"
    },
    {
      "lookupId": 5,
      "code": "SP4",
      "name": "Species 4",
      "lookupCategory": "Species"
    },
    {
      "lookupId": 6,
      "code": "SP5",
      "name": "Species 5",
      "lookupCategory": "Species"
    }
]
~~~~
The map can then display a drop down containing all of the returned species. The user selects 'Species 3', and the map queries the Geoserver with a OGC XML FILTER query as shown in the example below.
~~~~
http://jnccdev-geo.esdm.co.uk/emodnet/wms?service=WMS&version=1.1.0&request=GetMap&layers=emodnet:eusm2016_200&
styles=&bbox=-4047295.25,2907255.5,4693708.0,1.272164E7&width=684&height=768&srs=EPSG:3857&format=image/jpeg&
FILTER=<Filter><PropertyIsEqualTo><PropertyName>species</PropertyName><Literal>SP3</Literal></PropertyIsEqualTo></Filter>
~~~~

Complex filters can only be input via a textbox at present. They return the parameters needed for a SQL view, e.g.:

~~~~
http://jnccdev-geo.esdm.co.uk/emodnet/wms?service=WMS&version=1.1.0&request=GetMap&layers=emodnet:eusm2016_200&
styles=&bbox=-4047295.25,2907255.5,4693708.0,1.272164E7&width=684&height=768&srs=EPSG:3857&format=image/jpeg&
viewparams=species:SP3
~~~~

#### Lookup
This table holds all of the lookups that might be needed. They are all stored in one table, but lookup sets can be categorised so that particular LookupCategories can be queried for.
~~~~
        public long LookupId { get; set; }      //unique Lookup ID
        public string Code { get; set; }        //lookup code (maps to value in a select box)
        public string Name { get; set; }        //lookup name (maps to the text in a select box)
        public string LookupCategory { get; set; } //which lookup category am I in?
~~~~

## API Endpoints
The following API endpoints are currently defined, and return real test data which is stored in the database.
You can test them yourselves :)

#### Return a list of Maps
http://jnccdev-api.esdm.co.uk/api/MapId
or
http://jnccdev-api.esdm.co.uk/api/MapInstance
Returns a JSON array of objects:
~~~~
[
    {
      "mapInstanceId": 1,
      "name": "EMODnet",
      "description": "<p>Configurable <strong>EMODnet</strong> description.</p><p><a href=\"http://www.emodnet.eu/\" target=\"_blank\">EMODnet</a></p>"
    },
    {
      "mapInstanceId": 2,
      "name": "OSPAR",
      "description": "<p>Configurable <strong>OSPAR</strong> description.</p><p><a href=\"https://www.ospar.org/\" target=\"_blank\">OSPAR</a></p>"
    }
]
~~~~
#### Return a specific map by Name or by mapInstanceId
http://jnccdev-api.esdm.co.uk/api/MapInstance/emodnet
or
http://jnccdev-api.esdm.co.uk/api/MapId/1
Returns a JSON Object:
~~~~
{
    "mapInstanceId": 1,
    "name": "EMODnet",
    "description": "<p>Configurable <strong>EMODnet</strong> description.</p><p><a href=\"http://www.emodnet.eu/\" target=\"_blank\">EMODnet</a></p>",
    "center": [
          -3.507729,
          52.304535
    ],
    "zoom": 6,
    "baseLayers": [
      {
        "baseLayerId": 1,
        "name": "OpenStreetMap",
        "metadataUrl": "http://openstreetmap.org",
        "type": "OSM",
        "url": "//{a-f}.osm.esdm.co.uk/osm/900913/c/{z}/{x}/{y}.png",
        "visible": true
      },
      {
        "baseLayerId": 2,
        "name": "OpenTopoMap",
        "metadataUrl": "http://opentopomap.org",
        "type": "OSM",
        "url": "//{a-f}.osm.esdm.co.uk/osm/900913/tc/{z}/{x}/{y}.png",
        "visible": false
      }
    ],
    "layerGroups": [
      {
        "layerGroupId": 1,
        "name": "EMODnet broad-scale seabed habitat map for Europe (EUSeaMap)",
        "description": "<p>Collection of <strong>Layers</strong></p>",
        "order": 10,
        "mapInstanceId": 1,
        "layers": [
          {
            "layerId": 1,
            "name": "EUNIS/full-detail habitat classification",
            "metadataDescription": "Broad-scale seabed habitat map for all European waters. Classified in EUNIS classification system, except where translation is not possible.",
            "metadataUrl": "http://gis.ices.dk/geonetwork/srv/eng/catalog.search#/metadata/02a444c8-bd2d-4e15-8e69-806059103760",
            "downloadURL": "http://www.emodnet-seabedhabitats.eu/access-data/download-data/?linkid=1",
            "subLayerGroup": null,
            "type": "WMS",
            "url": "//jnccdev-geo.esdm.co.uk/emodnet/wms",
            "layerName": "eusm2016",
            "styleName": null,
            "order": 1,
            "visible": true,
            "opacity": 0.5,  
            "center": [
                   -3.507729,
                  52.304535
            ],
            "zoom": 6,
            "layerGroupId": 1,
            "filters": [
              {
                "filterId": 1,
                "name": "Habitat Filter",
                "description": "<p>A Filter for <strong>Habitats</strong></p>",
                "metadataUrl": "",
                "type": "Lookup",
                "attribute": "habitat",
                "lookupCategory": "Habitat",
                "layerId": 1
              },
              {
                "filterId": 2,
                "name": "Species Filter",
                "description": "<p>A Filter for <strong>Species</strong></p>",
                "metadataUrl": "",
                "type": "Lookup",
                "attribute": "species",
                "lookupCategory": "Species",
                "layerId": 1
              }
            ]
          },
          {
            "layerId": 2,
            "name": "MSFD Benthic Broad Habitat Types",
            "metadataDescription": "Broad-scale seabed habitat map for all European waters. Classified into Marine Strategy Framework Directive Benthic Broad Habitat Types.",
            "metadataUrl": "http://gis.ices.dk/geonetwork/srv/eng/catalog.search#/metadata/d23d0516-6ff4-4fb8-bf78-c11991cef78b",
            "downloadURL": "http://www.emodnet-seabedhabitats.eu/access-data/download-data/?linkid=1",
            "subLayerGroup": null,
            "type": "WMS",
            "url": "//jnccdev-geo.esdm.co.uk/emodnet/wms",
            "layerName": "eusm_msfd",
            "styleName": null,
            "order": 11,
            "visible": true,
            "opacity": 0.5,
            "center": [
                   -3.507729,
                  52.304535
            ],
            "zoom": 6,
            "layerGroupId": 1,
            "filters": [
              {
                "filterId": 3,
                "name": "Habitat Filter",
                "description": "<p>A Filter for <strong>Habitats</strong></p>",
                "metadataUrl": "",
                "type": "Lookup",
                "attribute": "habitat",
                "lookupCategory": "Habitat",
                "layerId": 2
              }
            ]
          },
          {
            "layerId": 3,
            "name": "Substrate type",
            "metadataDescription": "Classified biological zones for all European waters. One of several habitat descriptors used to determine the final habitat type.",
            "metadataUrl": "http://gis.ices.dk/geonetwork/srv/eng/catalog.search#/metadata/ad20fbc7-37d4-40b5-a246-8cdb321e4654",
            "downloadURL": "http://www.emodnet-seabedhabitats.eu/access-data/download-data/?linkid=1",
            "subLayerGroup": "Classified habitat descriptors",
            "type": "WMS",
            "url": "//jnccdev-geo.esdm.co.uk/emodnet/wms",
            "layerName": "eusm_bio",
            "styleName": null,
            "order": 12,
            "visible": true,
            "opacity": 0.5,
            "center": [
                   -3.507729,
                  52.304535
            ],
            "zoom": 6,
            "layerGroupId": 1,
            "filters": [
              {
                "filterId": 4,
                "name": "Species Filter",
                "description": "<p>A Filter for <strong>Species</strong></p>",
                "metadataUrl": "",
                "type": "Lookup",
                "attribute": "species",
                "lookupCategory": "Species",
                "layerId": 3
              }
            ]
          },
          {
            "layerId": 4,
            "name": "Substrate type",
            "metadataDescription": "Classified seabed substrate types for all European waters. One of several habitat descriptors used to determine the final habitat type. Based on the EMODnet Geology seabed substrate product.",
            "metadataUrl": "http://gis.ices.dk/geonetwork/srv/eng/catalog.search#/metadata/15adae05-99f0-4275-88c3-26d7908b9f0e",
            "downloadURL": "http://www.emodnet-seabedhabitats.eu/access-data/download-data/?linkid=1",
            "subLayerGroup": "Classified habitat descriptors",
            "type": "WMS",
            "url": "//jnccdev-geo.esdm.co.uk/emodnet/wms",
            "layerName": "eusm_sub",
            "styleName": null,
            "order": 2,
            "visible": true,
            "opacity": 0.5,
            "center": [
                   -3.507729,
                  52.304535
            ],
            "zoom": 6,
            "layerGroupId": 1,
            "filters": []
          },
          {
            "layerId": 5,
            "name": "EUNIS classification for the UK shelf area at 3 arc-second resolution",
            "metadataDescription": "Case-study in the use of the \"EUSeaMap\" model to drive a higher resolution three arc-second broad-scale habitat map for the UK shelf where sufficient data are available.",
            "metadataUrl": "",
            "downloadURL": "",
            "subLayerGroup": "Regional broad-scale seabed habitat maps",
            "type": "WMS",
            "url": "//jnccdev-geo.esdm.co.uk/emodnet/wms",
            "layerName": "uksm2016",
            "styleName": null,
            "order": 21,
            "visible": true,
            "opacity": 0.5,
            "center": [
                   -3.507729,
                  52.304535
            ],
            "zoom": 6,
            "layerGroupId": 1,
            "filters": []
          }
        ]
      },
      {
        "layerGroupId": 2,
        "name": "Environmental variables that influence habitat type",
        "description": "<p>Collection of <strong>Layers</strong></p>",
        "order": 20,
        "mapInstanceId": 1,
        "layers": [
          {
            "layerId": 6,
            "name": "Another Layer 1",
            "metadataDescription": "Decription",
            "metadataUrl": "#",
            "downloadURL": "#",
            "subLayerGroup": "Regional broad-scale seabed habitat maps",
            "type": "WMS",
            "url": "//jnccdev-geo.esdm.co.uk/emodnet/wms",
            "layerName": "eusm_oxy",
            "styleName": null,
            "order": 21,
            "visible": true,
            "opacity": 0.5,
            "center": [
                   -3.507729,
                  52.304535
            ],
            "zoom": 6,
            "layerGroupId": 2,
            "filters": []
          },
          {
            "layerId": 7,
            "name": "Another Layer 2",
            "metadataDescription": "Decription",
            "metadataUrl": "#",
            "downloadURL": "#",
            "subLayerGroup": "Regional broad-scale seabed habitat maps",
            "type": "WMS",
            "url": "//jnccdev-geo.esdm.co.uk/emodnet/wms",
            "layerName": "eusm_oxy",
            "styleName": null,
            "order": 21,
            "visible": true,
            "opacity": 0.5,
            "center": [
                   -3.507729,
                  52.304535
            ],
            "zoom": 6,
            "layerGroupId": 2,
            "filters": []
          }
        ]
      }
    ]
}
~~~~
#### Return a list of Lookup categories:
http://jnccdev-api.esdm.co.uk/api/Lookup
~~~~
[
    "Habitat",
    "Species"
]
~~~~
#### Return a list of Lookups in a particular Category:
http://jnccdev-api.esdm.co.uk/api/Lookup/Habitat
~~~~
[
    {
      "lookupId": 7,
      "code": "HB0",
      "name": "Habitat 0",
      "lookupCategory": "Habitat"
    },
    {
      "lookupId": 8,
      "code": "HB1",
      "name": "Habitat 1",
      "lookupCategory": "Habitat"
    },
    {
      "lookupId": 9,
      "code": "HB2",
      "name": "Habitat 2",
      "lookupCategory": "Habitat"
    },
    {
      "lookupId": 10,
      "code": "HB3",
      "name": "Habitat 3",
      "lookupCategory": "Habitat"
    },
    {
      "lookupId": 11,
      "code": "HB4",
      "name": "Habitat 4",
      "lookupCategory": "Habitat"
    },
    {
      "lookupId": 12,
      "code": "HB5",
      "name": "Habitat 5",
      "lookupCategory": "Habitat"
    }
]
~~~~

# Database fields and conversion to JSON

For the /api/mapInstance/{name} and /api/MapId/{id} endpoints, some of the field names in the 'MapInstance' and 'Layer' database tables are converted or re-mapped into JSON Array fields.

In MapInstance:
~~~~
public string MapCentre = "[-3.507729,  52.304535]"
~~~~
becomes an array in the JSON response:
~~~~
"center": [
   -3.507729,
   52.304535
]
~~~~

Also in Layer:
~~~~
public string LayerCentre = "[-3.507729,  52.304535]"
~~~~
becomes an array in the JSON response:
~~~~
"center": [
   -3.507729,
   52.304535
]
~~~~

Other database fields are mapped with no conversion:

MapInstance:

| Database Field Name | JSON field name |
| --- | --- |
| MapZoom | zoom |

Layer:

| Database Field Name | JSON field name |
| --- | --- |
| LayerOrder | order |
| LayerVisible | visible |
| LayerOpacity | opacity |
| LayerZoom | zoom |

