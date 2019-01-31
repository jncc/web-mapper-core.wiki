This document is Work In Progress and likely to change as the project develops.

## Database Schema
The initial schema we have developed looks like this:
![screenshot_2019-01-31_13-43-49](https://user-images.githubusercontent.com/725219/52057956-4ff32880-255e-11e9-97af-9f3e15d6fa07.png)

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
This table holds the list of available Maps. Each Map record consist of the following fields which are defined in the web-api as:
~~~~
        public long MapInstanceId { get; set; }     //Unique Map Instance ID
        public string Name { get; set; }            //Map name
        public string Description { get; set; }     //Map description (may contain HTML)
        public string Centre { get; set; }          //Initial Map Centre in EPSG:4326, e.g. [-3.5,52.25]
        public int Zoom { get; set; }               //Initial Zoom Level 1-22
        public string BaseLayerList { get; set; }   //Comma separated list of (either BaseLayerIds or Names)
        public string VisibleBaseLayer { get; set; }//which BaseLayer is initially visible? (either BaseLayerId or Name)
~~~~
We chose the hold a list of baselayers in BaseLayerList (which can be BaseLayerIds or Names) rather than hold the baselayer's of each map in a child table, so that the baselayer definitions could be re-used across multiple maps without having to re-specify them over and over again. We also specify which BaseLayer is visible by default (by Name or by BaseLayerId).

#### LayerGroup
This table holds the list of Layer Groups.
~~~~
        public long LayerGroupId { get; set; }   //Unique LayerGroup ID
        public string Name { get; set; }         //Layer Group Name
        public string Description { get; set; }  //Short Descriptive text about the LayerGroup (can contain HTML)
        //foreign keys
        public long MapInstanceId { get; set; }  //Which MapInstance do I belong to?
~~~~

#### Layer
This is the list of Layers which belong to LayerGroups. Some layers can be further placed into a SubLayerGroup if this field is not null.
~~~~
        public long LayerId { get; set; }         //Unique Layer ID
        public string Name { get; set; }          //Layer Name
        public string Description { get; set; }   //Short Descriptive text about the layer (can contain HTML)
        public string MetadataUrl { get; set; }   //(?) Icon after Layer Name
        public string SubLayerGroup { get; set; } //Optional sub group to be grouped in or NULL
        public string Type { get; set; }          //Layer Source type e.g. WMS WMTS Tile etc.
        public string Url { get; set; }           //Base Url not including filter params
        public long Order { get; set; }           //Initial Order in the Layer Group (or SubLayerGroup)
        public Boolean Visible { get; set; }      //Initial Visibility
        [Range(0.0f,1.0f)]
        public float Opacity { get; set; }        //Initial Opacity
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
        
        //foreign keys
        public long LayerId { get; set; }           //which Layer do I belong to?
~~~~
We think it might work like this:

The Attribute field is what needs to be send to geoserver in the query for the map, e.g. 'species'.
The Type is the type of filter presented to the user, so Date would be a date picker, Boolean would be a check box returning 'true' or 'false', and Text is a textbox returning free text. The other two provide the user with a choice of items in a select box or multi-select box.

If the Type is 'Lookup' or LookupMulti', then the Map will perform a query to the web-api with the value of the LookupCategory field. The Api will return a list of items with a Code and a Description. The Codes are valid values that may be given to the Attribute when sent as a query to geoserver.

Here is an example.
 Type is set to 'Lookup'
 Attribute is set to 'species'
 LookupCategory is set to 'Species'.

The map will send a query to /api/Lookup/Species and will be given a list (in JSON):
~~~~
{
  "lookupResults": [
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
}
~~~~
The map can then display a drop down containing five species. The user selects 'Species 3', and the map queries the geoserver with a query parameter 'species=SP3'.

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

#### Return a list of Maps:
http://jnccdev-api.esdm.co.uk/api/Map
~~~~
{
  "mapInstances": [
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
}
~~~~
#### Return a specific map by mapInstanceId or by Name:
http://jnccdev-api.esdm.co.uk/api/Map/2
or
http://jnccdev-api.esdm.co.uk/api/MapByName/OSPAR
~~~~
{
  "mapInstance": {
    "mapInstanceId": 2,
    "name": "OSPAR",
    "description": "<p>Configurable <strong>OSPAR</strong> description.</p><p><a href=\"https://www.ospar.org/\" target=\"_blank\">OSPAR</a></p>",
    "centre": "[-3.507729, 52.304535]",
    "zoom": 6,
    "baseLayerList": "OpenStreetMap,OpenTopoMap",
    "visibleBaseLayer": "OpenTopoMap",
    "baseLayers": [
      {
        "baseLayerId": 1,
        "name": "OpenStreetMap",
        "metadataUrl": "http://openstreetmap.org",
        "type": "OSM",
        "url": "//{a-f}.osm.esdm.co.uk/osm/900913/c/{z}/{x}/{y}.png",
        "visible": false
      },
      {
        "baseLayerId": 2,
        "name": "OpenTopoMap",
        "metadataUrl": "http://opentopomap.org",
        "type": "OSM",
        "url": "//{a-f}.osm.esdm.co.uk/osm/900913/tc/{z}/{x}/{y}.png",
        "visible": true
      }
    ],
    "layerGroups": [
      {
        "layerGroupId": 2,
        "name": "Collection of Layers",
        "description": "<p>Collection of <strong>Layers</strong></p>",
        "mapInstanceId": 2,
        "layers": [
          {
            "layerId": 3,
            "name": "Overlay Layer 3",
            "description": "<p>An Overlay Layer</p>",
            "metadataUrl": null,
            "subLayerGroup": null,
            "type": "WMS",
            "url": "",
            "order": 1,
            "visible": true,
            "opacity": 0.5,
            "layerGroupId": 2,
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
            "name": "Overlay Layer 4",
            "description": "<p>An Overlay Layer</p>",
            "metadataUrl": null,
            "subLayerGroup": null,
            "type": "WMS",
            "url": "",
            "order": 2,
            "visible": true,
            "opacity": 0.5,
            "layerGroupId": 2,
            "filters": []
          }
        ]
      }
    ]
  }
}
~~~~
#### Return a list of Lookup categories:
http://jnccdev-api.esdm.co.uk/api/Lookup
~~~~
{
  "lookupCategories": [
    "Habitat",
    "Species"
  ]
}
~~~~
#### Return a list of Lookups in a particular Category:
http://jnccdev-api.esdm.co.uk/api/Lookup/Habitat
~~~~
{
  "lookupResults": [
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
}
~~~~


