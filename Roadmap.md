# On the roadmap
This roadmap represents what we will be working on (ie. features that are definitely planned and on the roadmap for inclusion). These features could also be tackled by community members if they are interested in speeding up the development cycle.

## 2.0.0 - 2015

* Several Beta versions of Esri Leaflet 2.0.0 (which requires a minimum of Leaflet 1.0.0-beta.1) have already been released.
* We will be backporting bug fixes, but not new functionality, into version 1.0.0, (which is compatible with Leaflet 0.7.3)

### Esri Leaflet Routing Plugin - ?

An early draft / proposed API can be found [here](https://github.com/esri/esri-leaflet-routing)

### Updated Esri Leaflet Demographic Plugin - ?

The original Esri Leaflet [demographic plugin](https://github.com/Esri/esri-leaflet-demographic-layer) is no longer compatible and has been deprecated. A new plugin for consuming the GeoEnrichment Service and Demographic Maps will be available soon.

## **Not** on the roadmap

### Loading ArcGIS Online and Portal webmaps by id

Because of the complexity of the web map JSON [spec](http://resources.arcgis.com/en/help/arcgis-rest-api/index.html#/Web_maps_and_ArcGIS_services/02r30000004m000000/), the primary team maintaining Esri Leaflet has no plans to implement support for loading webmaps via ID as you can in the [ArcGIS API for Javascript](https://developers.arcgis.com/javascript/jssamples/ags_createwebmapid.html).  

That being said, it is definitely plausible that this functionality could be wrapped in its own plugin.  See [this issue](https://github.com/Esri/esri-leaflet/issues/182) for more information.