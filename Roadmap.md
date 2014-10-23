This roadmap represents what me (Patrick Arlt) will be working on and what features are definitely planned and on the roadmap for inclusion. These features could also be tackled by community members willing to implement these features to speed up the development cycle.

## Beta 6 - Late Summer/Fall 2014
* [X] `L.esri.Layers.ImageLayer` class
* [X] `L.esri.Tasks.Find` for Map Services
* [X] `L.esri.Tasks.Query` should be able to work with Map Services and Images Services
* [X] Enhance test coverage (mostly around events)
* [X] Add additional events to Feature Layers `createLayer`, `addLayer`, `removeLayer`

## 1.0.0 - Fall/Winter 2014
* [X] Automate release process
* [X] Install via Bower, Component and NPM (https://github.com/Leaflet/Leaflet/blob/master/build/publish.sh might be helpful here)
* [X] Travis CI testing
* [X] Support for `dynamicLayers` on `L.esri.DynamicMapLayer` - overall not worth the effort. Very few people make use of this feature and it would complicate the implementation greatly.
* [X] Look into testing on Sauce Labs - https://github.com/Esri/esri-leaflet/issues/382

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