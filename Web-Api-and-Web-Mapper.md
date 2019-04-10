# Introduction

The web-api and the web-mapper services currently live on the same server - and there is one server for Emodnet maps and another server for MPA maps. This does not necessarily have to be the case. Each service could be on a different server with, for example, one web-api service feeding many mappers.

The directory structures for the web-api and the web-mapper are installed in /home/esdm . 

## Web-Api

<details>
  <summary><b>Click here to view the directory and file structure for the web-api</b></summary>
  <p>

~~~
dotnet-published
└──jncc-web-api
    ├── appsettings.Development.json
    ├── appsettings.emod.json   <--this file only present on emodnet
    ├── appsettings.json
    ├── appsettings.mpa.json    <--this file only present on MPA
    ├── dotnet-aspnet-codegenerator-design.dll
    ├── ICSharpCode.SharpZipLib.dll
    ├── jncc-web-api.deps.json
    ├── jncc-web-api.dll
    ├── jncc-web-api.pdb
    ├── jncc-web-api.runtimeconfig.json
    ├── jncc-web-api.Views.dll
    ├── jncc-web-api.Views.pdb
    ├── Microsoft.CodeAnalysis.CSharp.Workspaces.dll
    ├── Microsoft.CodeAnalysis.Workspaces.dll
    ├── Microsoft.EntityFrameworkCore.Abstractions.dll
    ├── Microsoft.EntityFrameworkCore.Design.dll
    ├── Microsoft.EntityFrameworkCore.dll
    ├── Microsoft.EntityFrameworkCore.Relational.dll
    ├── Microsoft.VisualStudio.Web.CodeGeneration.Contracts.dll
    ├── Microsoft.VisualStudio.Web.CodeGeneration.Core.dll
    ├── Microsoft.VisualStudio.Web.CodeGeneration.dll
    ├── Microsoft.VisualStudio.Web.CodeGeneration.EntityFrameworkCore.dll
    ├── Microsoft.VisualStudio.Web.CodeGeneration.Templating.dll
    ├── Microsoft.VisualStudio.Web.CodeGeneration.Utils.dll
    ├── Microsoft.VisualStudio.Web.CodeGenerators.Mvc.dll
    ├── Microsoft.Win32.SystemEvents.dll
    ├── Npgsql.dll
    ├── Npgsql.EntityFrameworkCore.PostgreSQL.dll
    ├── NPOI.dll
    ├── NPOI.OOXML.dll
    ├── NPOI.OpenXml4Net.dll
    ├── NPOI.OpenXmlFormats.dll
    ├── NuGet.Frameworks.dll
    ├── Remotion.Linq.dll
    ├── runtimes
    │   ├── unix
    │   │   └── lib
    │   │       └── netcoreapp2.0
    │   │           └── System.Drawing.Common.dll
    │   └── win
    │       └── lib
    │           └── netcoreapp2.0
    │               ├── Microsoft.Win32.SystemEvents.dll
    │               └── System.Drawing.Common.dll
    ├── System.Composition.AttributedModel.dll
    ├── System.Composition.Convention.dll
    ├── System.Composition.Hosting.dll
    ├── System.Composition.Runtime.dll
    ├── System.Composition.TypedParts.dll
    ├── System.Drawing.Common.dll
    ├── System.Interactive.Async.dll
    ├── TestData
    │   ├── EunisHabitats.json
    │   └── OsparHabitats.json
    ├── web.config
    └── wwwroot
        ├── css
        │   └── site.css
        ├── favicon.ico
        ├── js
        │   └── site.js
        └── lib
            ├── bootstrap
            │   ├── dist
            │   │   ├── css
            │   │   │   ├── bootstrap.css
            │   │   │   ├── bootstrap.css.map
            │   │   │   ├── bootstrap-grid.css
            │   │   │   ├── bootstrap-grid.css.map
            │   │   │   ├── bootstrap-grid.min.css
            │   │   │   ├── bootstrap-grid.min.css.map
            │   │   │   ├── bootstrap.min.css
            │   │   │   ├── bootstrap.min.css.map
            │   │   │   ├── bootstrap-reboot.css
            │   │   │   ├── bootstrap-reboot.css.map
            │   │   │   ├── bootstrap-reboot.min.css
            │   │   │   └── bootstrap-reboot.min.css.map
            │   │   └── js
            │   │       ├── bootstrap.bundle.js
            │   │       ├── bootstrap.bundle.js.map
            │   │       ├── bootstrap.bundle.min.js
            │   │       ├── bootstrap.bundle.min.js.map
            │   │       ├── bootstrap.js
            │   │       ├── bootstrap.js.map
            │   │       ├── bootstrap.min.js
            │   │       └── bootstrap.min.js.map
            │   └── LICENSE
            ├── jquery
            │   ├── dist
            │   │   ├── jquery.js
            │   │   ├── jquery.min.js
            │   │   └── jquery.min.map
            │   └── LICENSE.txt
            ├── jquery-validation
            │   ├── dist
            │   │   ├── additional-methods.js
            │   │   ├── additional-methods.min.js
            │   │   ├── jquery.validate.js
            │   │   └── jquery.validate.min.js
            │   └── LICENSE.md
            └── jquery-validation-unobtrusive
                ├── jquery.validate.unobtrusive.js
                ├── jquery.validate.unobtrusive.min.js
                └── LICENSE.txt

~~~


  </p>
</details>

The config file that needs to be edited depends on whether the web-api is running in Development or Production mode. This is determined by an environment variable called ASPNETCORE_ENVIRONMENT which is set in the systemd service file for the web-api dotnet process.
Valid values are:
ASPNETCORE_ENVIRONMENT=Production
or
ASPNETCORE_ENVIRONMENT=Development

For Production mode the config file is called appsetting.json.
For Development mode the config file is called appsetting.Development.json.

The config file contains settings that the web-api will use.
<details>
  <summary><b>Click here to view the config file settings that the web-api uses</b></summary>
  <p>

~~~

{
    "Logging": {
      "LogLevel": {
        "Default": "Warning"
      }
    },
    "AllowedHosts": "*",
    "ConnectionStrings": {
      "JNCCWebApiDatabase": "Host=xxxxx;Database=xxxxx;Username=xxxxx;Password=xxxxx;SSL Mode=Require;Trust Server Certificate=true"
    },

    "WebApiConfig": {
      "TestDataWMSUrl": "//staging.ows.emodnet-seabedhabitats.eu/emodnet/wms",
      "MaxGazetteerResults": 20
    }
}
~~~

  </p>
</details>

The settings that need changing for any particular instance are:
- the ConnectionStrings/JNCCWebApiDatabase which needs to provide the hostname, database name, username and password for the database access
- the WebApiConfig/MaxGazetteerResults to limit how many results are return tio the gazetteer during searching

The web-api service must be restarted if any config settings are changed. The easiest way to do this is just to kill the dotnet process that is running the web-api and let systemd restart it again.
~~~
kill $(pgrep -f -o 'jncc-web-api')
~~~

## Securing web-api
The web-api also provides basic CRUD pages which expose the database tables for editing. (e.g. https://api.emodnet-seabedhabitats.eu/Index1 for the index page).  The CRUD pages are on various URLs - these are not needed but do provide an easy way of making simple changes to the configuration without needing direct access to the database itself.

These need to be secured against public access.
The easiest way to do this is in the web server configuration - block access (or only allow access to certain IPs) to any URL that doesn't start with /api e.g.

~~~
<Location />
  Require ip 5.196.45.195
  Require ip 82.69.43.209
  Require ip 192.168.54
  Require ip 87.127.21.54
</Location>
<Location /api>
  Require all granted
</Location>
~~~

## Web-Mapper

<details>
  <summary><b>Click here to view the directory and file structure for the web-map</b></summary>
  <p>

~~~
web-published
└── jncc-web-map
    ├── 3rdpartylicenses.txt
    ├── assets
    │   ├── config
    │   │   ├── config.dev.json
    │   │   ├── config.prod.emod.json     <--this file only present on emodnet
    │   │   ├── config.prod.json
    │   │   └── config.prod.mpa.json      <--this file only present on MPA
    │   └── css
    │       ├── feature-info-styles.css
    │       └── map-styles.css
    ├── favicon.ico
    ├── fontawesome-webfont.674f50d287a8c48dc19b.eot
    ├── fontawesome-webfont.912ec66d7572ff821749.svg
    ├── fontawesome-webfont.af7ae505a9eed503f8b8.woff2
    ├── fontawesome-webfont.b06871f281fee6b241d6.ttf
    ├── fontawesome-webfont.fee66e712a8a08eef580.woff
    ├── index.html
    ├── main.d33c277b31422467f677.js
    ├── polyfills.d1c2677bcdc1809ca8d8.js
    ├── runtime.a4eb6643418a5ce3c6b2.js
    └── styles.f80e9feebad5bba3490a.js
~~~

  </p>
</details>

The config file is called config.prod.json and contains settings that the mapper will use.
<details>
  <summary><b>Click here to view the config file settings that the web-map uses</b></summary>
  <p>

~~~
{
    "name": "prod mapper",
    "logging": false,
    "apiUrl": "//api.mpa.jncc.gov.uk/api",
    "mapInstance": "MPA",
    "bingMapsApiKey": "Aga4e1A89vNBHNtP4nBTmHkKEECEgu5zxqVOjdpJ9LMSVoakhoOAOnLs4iNDrSOY"
}
~~~

  </p>
</details>

The settings that need changing for any particular instance are:
- the apiUrl which should point to the URL that provide the API services
- the mapInstance which selects the default map that is requested by the mapper from the API
- bingMapsApiKey which is the key received from Bing for their mapping services

Any changes made to this file are immediately reflected - i.e. no web server restart is required.

It is also possible to customise the look of the mapper by changing some CSS styles in the stylesheet file contained in the file web-published/jncc-web-map/assets/css/map-styles.css .
The styles that can be changed are listed below with their purpose:

<details>
  <summary><b>Click here to view 'web-published/jncc-web-map/assets/css/map-styles.css'</b></summary>
  <p>

~~~
/* Map Styles */

body {
    color: rgb(90, 90, 90);
}

/* Primary colours e.g. layer groups in the layer panel, dialog titles */
.primary {
    background-color: #0A71B4;
    color: white;
}

/* Secondary colours e.g. sub layer groups in the layer panel */
.secondary {
    background-color: #61AADF;
    color: white;
}

/* Tertiary colours e.g. layers in the layer panel */
.tertiary {
    background-color: aliceblue;
    color: rgb(90, 90, 90);
}

/* Title at the top of side panels */
.title {
    background-color: #012E58;
    color: white;
}

/* Highlight colour e.g. for external layers */
.highlight {
    background-color: #F8B334;
    color: #333;
}
~~~

  </p>
</details>

It is also possible to customise the getfeatureinfo responses in the file web-published/jncc-web-map/assets/css/feature-info-styles.css

<details>
  <summary><b>Click here to view the file 'web-published/jncc-web-map/assets/css/feature-info-styles.css'</b></summary>
  <p>

~~~
/* GetFeatureInfo Styles */

/* Default Geoserver featureInfo table */
table.featureInfo {
    border-collapse: collapse;
    margin: 1rem;
}

table.featureInfo, table.featureInfo th, table.featureInfo td {
    border: 1px solid black;
}

table.featureInfo th {
    background-color: #0A71B4;
    color: white;
    font-weight: 400;
}

table.featureInfo td {
    background-color: white;
    color: black;
    font-weight: 400;
}

table.featureInfo caption {
    font-size: 2rem;
    color: black;
    text-align: left;
}
~~~



## Using the Web Mapper in an Iframe

In order for the permalinks to correctly reflect the URL of the parent website that is hosting the Iframe, the following Javascript and HTML should be used on the hosting webpage. Make sure that the iframe src attribute is pointing to the URL of the Web Mapper.


<details>
  <summary><b>Click here to see the Javascript for Iframe insertion</b></summary>
  <p>

~~~
<div style="width: 100%; height: 600px;">
<iframe id="map-frame" style="width: 100%; height: 100%;" src="//jnccdev-map.esdm.co.uk/"></iframe>
</div>
<script>
function getSearchParameters() {
      var prmstr = window.location.search.substr(1);
      return prmstr != null && prmstr != "" ? transformToAssocArray(prmstr) : {};
}
function transformToAssocArray( prmstr ) {
    var params = {};
    var prmarr = prmstr.split("&");
    for ( var i = 0; i < prmarr.length; i++) {
        var tmparr = prmarr[i].split("=");
        params[tmparr[0]] = tmparr[1];
    }
    return params;
}
function applyParameters( paramlist ) {
    out="";
    for(i=0;i<paramlist.length;i++) {
        if(params[paramlist[i]]) {
            out += String.fromCharCode(38) + paramlist[i] + "=" + params[paramlist[i]];
            delete params[paramlist[i]];
        }
    }
    return out;
}
var params = getSearchParameters();
var mapsrc=applyParameters( ['zoom','center','layerIds','baseLayerId','activeFilters'] );
var ifp = window.location.origin + window.location.pathname;
if(Object.keys(params).length) {
    ifp += "?";
    for(var key in params) ifp += key + "=" + params[key] + String.fromCharCode(38);
    ifp = ifp.substr(0,ifp.length-1);
}
var p=document.getElementById('map-frame');
p.src = p.src + "?ifp=" + btoa(ifp) + mapsrc;
</script>
~~~

  </p>
</details>
