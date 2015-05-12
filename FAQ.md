* [What exactly is Esri Leaflet?  Is it a replacement for Leaflet?](#what-is-esri-leaflet)
* [Will Esri Leaflet replace the ArcGIS API for JavaScript?](#will-esri-leaflet-replace-the-arcgis-api-for-javascript)
* [What is the benefit of using Esri Leaflet over using Leaflet all by itself?](#why-use-esri-leaflet)
* [What are the goals of Esri Leaflet?](#what-are-the-goals-of-esri-leaflet)
* [When will Esri Leaflet leave beta?](#when-will-esri-leaflet-leave-beta)
* [How do you decide what features get included in Esri Leaflet?](#how-do-you-decide-what-features-get-included-in-esri-leaflet)
* [I have an idea! What should I do?](#i-have-an-idea-what-should-i-do)
* [When will you support "x"?](#when-will-you-support-x)
* [Can you implement feature "x"?](#can-you-implement-feature-x)
* [When will feature "x" get done?](#when-will-feature-x-get-done)
* [I want to contribute. How can I help?](#i-want-to-contribute-how-can-i-help)
* [I built something with Esri Leaflet can I show you?](#i-built-something-with-esri-leaflet-can-i-show-you)
* [I built a reusable component (layer type, api wrapper, ui control ect...) can I contribute it to Esri Leaflet?](#i-built-a-reusable-component-layer-type-api-wrapper-ui-control-ect-can-i-contribute-it-to-esri-leaflet)
* [What are the terms of use for Esri map tiles?](#what-are-the-terms-of-use-for-esri-map-tiles)
* [Which services require authentication?](#which-services-require-authentication)
* [What are some good Leaflet Plugins?](#what-are-some-good-leaflet-plugins)
* [What browsers does Esri Leaflet support?](#what-browsers-does-esri-leaflet-support)
* [What versions of ArcGIS Server does Esri Leaflet support?](#what-versions-of-arcgis-server-does-esri-leaflet-support)

### What is Esri Leaflet?

Esri Leaflet is a series of API plugins for the open-source javascript mapping library [Leaflet](http://leafletjs.com/).  It is *not* a fork/improvement/replacement for Leaflet, but rather additional code aimed at making it convenient, intuitive (and even pleasurable!) to mashup data and services from ArcGIS Server and ArcGIS Online in Leaflet applications.
 
### Will Esri Leaflet replace the ArcGIS API for JavaScript?

Absolutely not. Esri Leaflet does not have nearly the level of API completeness as the JS API in terms of covering all use cases and services that ArcGIS provides. Esri Leaflet only provides the most commonly used pieces of the ArcGIS Platform and makes them easily available in Leaflet.

If you are interested in a comparison of the ArcGIS API for Javascript and Esri Leaflet [checkout this presentation](http://patrickarlt.github.io/dev-summit-talk-esri-leaflet/#/). There is also a [video](http://video.esri.com/watch/3295/using-esri-leaflet-to-create-lightweight_dash_modular-web-maps) of this talk being given at the Esri Dev Summit 2014

Because of Leaflet's rich plugin ecosystem Esri Leaflet users can leverage Leaflet plugins to fill some of the features that are not implemented by Esri Leaflet. A list of good plugins can be found [in this FAQ](#what-are-some-good-leaflet-plugins) as well as the full [Leaflet plugin list](http://leafletjs.com/plugins.html).

### Why use Esri Leaflet?

Esri Leaflet greatly simplifies incorporating ArcGIS Server and ArcGIS Online services into Leaflet applications.  We see two different primary use cases for the plugins that we've created.
* Esri Leaflet is a great choice for developers who are excited about Leaflet and want to incorporate live authoritative content from government agencies and other organizations instead of relying on [ETL](http://en.wikipedia.org/wiki/Extract,_transform,_load) (followed by republishing static/duplicative content).
* Because Esri offers [low cost hosting](https://developers.arcgis.com/en/credits/) which makes it simple to publish feature services that emit native GeoJSON, Esri Leaflet also provides a viable alternative to developers who love Leaflet and prefer to skip maintaining a PostGIS instance and writing their own services to execute spatial queries.

### What are the goals of Esri Leaflet?

* Provide small reusable components for consuming Esri and ArcGIS services in Leaflet.
* Provide a solid core of utilities that can be used to help developers integrate ArcGIS Services into Leaflet
* Foster an ecosystem of plugins for consuming Esri and ArcGIS services in Leaflet. [Esri Leaflet Geocoder](https://github.com/Esri/esri-leaflet-geocoder) is the first.
* Provide wrappers for common tasks like visualizing and querying feature services.

### When will Esri Leaflet leave beta?

When it's ready. The beta period is essential for nailing the correct API structure and to allow experimentation so then when Esri Leaflet does leave beta there are no more massive API changes.

Esri Leaflet is on track to leave beta in 2015, shortly after Leaflet itself reaches its 1.0 milestone.

### How do you decide what features get included in Esri Leaflet?

* Will including the feature benefit a significant number of developers?
* Will including the feature allow for lots of new applications of Esri Leaflet?
* Will including the feature significantly impact the size of Esri Leaflet?
* How much work will it be to implement the feature?
* Are there multiple people who need or are suggesting the feature?

Features also might get built out as separate plugins that rely on the Esri Leaflet Core. The [Esri Leaflet Geocoder](https://github.com/Esri/esri-leaflet-geocoder) is one such plugin. 

If a feature looks like it be beneficial but might impact the size of the library or have a significant increase in complexity it makes a good candidate for a plugin.

### I have an idea! What should I do?

Please [file an issue](https://github.com/Esri/esri-leaflet/issues?state=open). Issues are a great way to discuss new ideas, build consensus and talk about implementation details.

### When will you support "x"?

Depends on what "x" is. There might already be work being done on the feature an issue filed to include the feature in the [issue tracker](https://github.com/Esri/esri-leaflet/issues). The feature might be a [good candidate for a plugin](https://github.com/Esri/esri-leaflet/issues?labels=Plugin+Canidate&page=1&state=open) or [on the roadmap](https://github.com/Esri/esri-leaflet/wiki/API-and-Plugin-Roadmap) for a future version.

Esri Leaflet also provides generic helper methods for [making requests to ArcGIS REST APIS](http://esri.github.io/esri-leaflet/api-reference/request.html) and for [converting between ArcGIS Geometries and GeoJSON objects](http://esri.github.io/esri-leaflet/api-reference/utils.html) that can be used by Leaflet. These methods can be combined to support a wide variety of service with a little work.

### Can you implement feature "x"?

It depends if it meets the above criteria for if a feature should be included or not. The feature might a perfect fit and go in the roadmap or it may be best as a separate plugin. [Filing an issue](https://github.com/Esri/esri-leaflet/issues?state=open) is a great way to get the discussion started.

### When will feature "x" get done?

You can [check the roadmap](https://github.com/Esri/esri-leaflet/wiki/API-and-Plugin-Roadmap) or the [milestones](https://github.com/Esri/esri-leaflet/issues/milestones) to see when features and releases are coming up.

### I want to contribute. How can I help?

Check out the [contributing guide](https://github.com/Esri/esri-leaflet/blob/master/CONTRIBUTING.md)!

### I built something with Esri Leaflet can I show you?

Absolutely! Share it on twitter with [@patrickarlt](http://twitter.com/patrickarlt) or [@esripdx](http://twitter.com/esripdx). You can add your project to the list in the readme too.

### I built a reusable component (layer type, api wrapper, ui control ect...) can I contribute it to Esri Leaflet?

It depends if it meets the above criteria. The feature might be a perfect fit in Esri Leaflet core or it may work better as a separate plugin. In general, we are happy to chat about it.  [Filing an issue](https://github.com/Esri/esri-leaflet/issues?state=open) is typically the best way to get the discussion started.

### What are the terms of use for Esri map tiles?

The terms are use are available here in a [plain english version](https://developers.arcgis.com/en/terms/). There is also a [FAQ](https://developers.arcgis.com/en/terms/faq/) that covers many common questions, including tile usage.

### Which services require authentication?

Premium Esri services like [directions](https://developers.arcgis.com/en/features/directions/), [GeoEnrichemnt](https://developers.arcgis.com/en/features/geo-enrichment/), and [spatial analysis](http://www.arcgis.com/features/features-spatial-analysis.html) all require authentication.

The Esri Basemaps are free to use and do not require authentication but have have limits to their monthly usage. You can learn more about the limits on the [Terms of Use FAQ](https://developers.arcgis.com/en/terms/faq/).

Geocoding is also free to use within monthly limits but if you need to persist the points in your own system you must authenticate. More information about this is available in the [Esri Leaflet Geocoder summary](https://github.com/Esri/esri-leaflet-geocoder#terms-and-conditions)

Authentication is also required if you want to use private services on your ArcGIS Online account (services that have not been shared publically).

Learn more about getting [tokens and authentication](https://developers.arcgis.com/authentication/index.html).


### What are some good Leaflet Plugins?

Make sure you check out the full list of [Leaflet plugins](http://leafletjs.com/plugins.html).

* [Leaflet.draw](https://github.com/Leaflet/Leaflet.draw) - Drawing handlers for Leaflet shapes.
* [Leaflet.label](https://github.com/Leaflet/Leaflet.label) - Add static text labels to the map, markers and shapes.
* [Proj4Leafelt](https://github.com/kartena/Proj4Leaflet) - Use proj4js to handle a wide variety of spatial references.
* [Leaflet.fullscreen](https://github.com/Leaflet/Leaflet.fullscreen) - Take a map full screen using the new HTML 5 fullscreen APIs.
* [Leaflet.zoomslider](http://kartena.github.io/Leaflet.zoomslider/) - A zoom slider control.
* [Leaflet.Pancontrol](http://kartena.github.io/Leaflet.Pancontrol/) - A control for panning the map.
* [Leaflet-MiniMap](https://github.com/Norkart/Leaflet-MiniMap) - A minimap control.
* [Leaflet.loading](https://github.com/ebrelsford/Leaflet.loading) - Customizable loading spinner.
* [Leaflet.contextmenu](https://github.com/aratcliffe/Leaflet.contextmenu) - Customizable right click menu
* [Leaflet.NavBar](https://github.com/davidchouse/Leaflet.NavBar) - Simple navigation toolbar with foreward/backward and home buttons.
* [Leaflet.Locate](https://github.com/domoritz/leaflet-locatecontrol) - Use the HTML 5 Geolocation API to center the map.
* [Omnivore](https://github.com/mapbox/leaflet-omnivore) - Consume CSV, KML, GPX, WKT and TopoJSON data with Leafelt
* [Leaflet.MagnifyingGlass](https://github.com/bbecquet/Leaflet.MagnifyingGlass) - A Magnifying glass style interface for Leaflet.

### What browsers does Esri Leaflet support?

Esri Leaflet supports the same browsers as Leaflet http://leafletjs.com/features.html with the exception of Internet Explorer 7. If you need IE 7 support please use the [ArcGIS API for JavaScript](https://developers.arcgis.com/javascript/).

### What versions of ArcGIS Server does Esri Leaflet support?

In general Esri Leaflet supports any version of ArcGIS Sever that is not retired. You can see if you version of ArcGIS Server is supported in [this support lifecycle document](http://downloads.esri.com/support/product%20life%20cycle/server_gis/ArcGISServer_PLC.pdf).

If you server is not setup for CORS (pre 10.1) you will either need to [setup CORS on your server]() or use the `useCORS` option to `false` when using Esri Leaflet.

ArcGIS Server 9.3 is not supported. There are known bugs with `L.esri.DynamicMapLayer`.