This roadmap represents what me (Patrick Arlt) will be working on and what features are definitely planned and on the roadmap for inclusion. These features could also be tackled by community members willing to implement these features to speed up the development cycle.

## 1.0.0 - Fall/Winter 2014

Esri Leaflet 1.0.0 will be released shortly after the Leaflet 1.0.0 release and will ONLY be compatible with Leaflet 1.0.0 or higher.

## Esri Leaflet Routing Plugin - Fall/Winter 2014

Unsure if these should be services or tasks.

* `L.esri.Services.Directions`
* `L.esri.Services.DriveTimeService`
* `L.esri.Services.WalkTimeService`
* `L.esri.Services.ClosestFacilityService`
* `L.esri.Layers.DirectionsLayer`
* `L.esri.Layers.TrafficLayer`

## Updated Esri Leaflet Demographic Plugin - Fall/Winter 2014

Retire the current https://github.com/Esri/esri-leaflet-demographic-layer plugin for a new plugin to handle a wider variety of demographic tasks. L.esri.Layers.DemographicLayer should be able to inherit from DynamicMapLayer to keep the codebase small.

Unsure if enrichment should be done as a task or a service.

* `L.esri.Layers.DemographicLayer`
* `L.esri.Services.EnrichmentService`