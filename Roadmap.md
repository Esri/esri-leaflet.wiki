This roadmap represents what me (Patrick Arlt) will be working on and what features are definitely planned and on the roadmap for inclusion. These features could also be tackled by community members willing to implement these features to speed up the development cycle.

## Beta 6 - Late Summer/Fall 2014
* [ ] `L.esri.Layers.ImageLayer` class
* [ ] `L.esri.Tasks.Find` for Map Services
* [ ] `L.esri.Tasks.Query` should be able to work with Map Services and Images Services
* [ ] Enhance test coverage (mostly around events)
* [ ] Add additional events to Feature Layers `createLayer`, `addLayer`, `removeLayer`
* [ ] Support for `dynamicLayers` on `L.esri.DynamicMapLayer`

## 1.0.0 - Fall/Winter 2014
* [ ] Automate release process
* [ ] Install via Bower, Component and NPM (https://github.com/Leaflet/Leaflet/blob/master/build/publish.sh might be helpful here)
* [ ] Travis CI testing
* [ ] Look into testing on Sauce Labs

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