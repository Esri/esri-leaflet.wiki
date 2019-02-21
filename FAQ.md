* [What are the terms of use for Esri map tiles?](https://github.com/esri/esri-leaflet#terms)
* [What exactly is Esri Leaflet?  Is it a replacement for Leaflet?](#what-is-esri-leaflet)
* [Will Esri Leaflet replace the ArcGIS API for JavaScript?](#will-esri-leaflet-replace-the-arcgis-api-for-javascript)
* [What is the benefit of using Esri Leaflet over using Leaflet all by itself?](#why-use-esri-leaflet)
* [What are the goals of Esri Leaflet?](#what-are-the-goals-of-esri-leaflet)
* [Can I use Esri Leaflet with Leaflet Version 1.x?](#can-i-use-esri-leaflet-with-leaflet-version-10x)
* [How do you decide what features get included in Esri Leaflet?](#how-do-you-decide-what-features-get-included-in-esri-leaflet)
* [I have an idea! What should I do?](#i-have-an-idea-what-should-i-do)
* [When will you support "x"?](#when-will-you-support-x)
* [Can you implement feature "x"?](#can-you-implement-feature-x)
* [I want to contribute. How can I help?](#i-want-to-contribute-how-can-i-help)
* [I built something with Esri Leaflet can I show you?](#i-built-something-with-esri-leaflet-can-i-show-you)
* [I built a reusable component (layer type, api wrapper, ui control etc...) can I contribute it to Esri Leaflet?](#i-built-a-reusable-component-layer-type-api-wrapper-ui-control-etc-can-i-contribute-it-to-esri-leaflet)
* [What are the terms of use for Esri map tiles?](#what-are-the-terms-of-use-for-esri-map-tiles)
* [Which services require authentication?](#which-services-require-authentication)
* [What are some good Leaflet Plugins?](#what-are-some-good-leaflet-plugins)
* [What browsers does Esri Leaflet support?](#what-browsers-does-esri-leaflet-support)
* [What versions of ArcGIS Server does Esri Leaflet support?](#what-versions-of-arcgis-server-does-esri-leaflet-support)
* [Upgrading the version of Esri Leaflet used in my app broke everything!](#upgrading-the-version-of-esri-leaflet-used-in-my-app-broke-everything)
* [Does Esri Leaflet support IE 'compatibility mode'?](#compatibility-mode)
* [I'm into TypeScript, but Esri Leaflet seems to be a vanilla JS thing. Can I find typings somewhere?](#typescript-typings)
* [When _exactly_ do I need to use a paid Esri developer account to deploy to production?](#deployment-plan)

### What is Esri Leaflet?

Esri Leaflet is a collection of API plugins for the open-source javascript mapping library [Leaflet](http://leafletjs.com/).  It is *not* a fork/improvement/replacement for Leaflet, but rather additional code aimed at making it convenient, intuitive (and even pleasurable!) to mashup data and services from ArcGIS Server and ArcGIS Online in Leaflet applications.
 
### Will Esri Leaflet replace the ArcGIS API for JavaScript?

Absolutely not. Esri Leaflet does not have nearly the level of API completeness as the ArcGIS API for JavaScript and does not provide coverage for all use cases and services that the ArcGIS platform provides. Esri Leaflet only concerns itself with the most commonly used pieces of the platform, aiming to make them more easily accessible in Leaflet. Esri Leaflet will not ever support [WebGL](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API), 3D scenes or map rotation.

While the project is open source, we have no plans to expand the surface area of this API beyond what is already present. This means that you should only choose Esri Leaflet for a project if the current (and future) requirements are already covered. If you're drawn to Leaflet because it plays nice with your JavaScript bundler/loader/framework of choice, check out [`esri-loader`](https://github.com/esri/esri-loader) and the [`arcgis-webpack-plugin`](https://github.com/Esri/arcgis-webpack-plugin).

If you are interested in a comparison of the ArcGIS API for Javascript and Esri Leaflet check out [this presentation](http://patrickarlt.github.io/dev-summit-talk-esri-leaflet/#/). There is also a [video](https://www.youtube.com/watch?v=h1HXau4gycs) of the talk given at the 2018 Esri Developer Summit.

### Why use Esri Leaflet?

Esri Leaflet greatly simplifies incorporating ArcGIS Server and ArcGIS Online services into Leaflet applications.  We see two different primary use cases for the plugins that we've created.
* Esri Leaflet is a great choice for developers who are excited about Leaflet and want to incorporate live authoritative content from government agencies and other organizations instead of relying on [ETL](http://en.wikipedia.org/wiki/Extract,_transform,_load) (followed by republishing static/duplicative content).
* Because Esri offers [rock bottom pricing](https://developers.arcgis.com/en/credits/) for hosting spatial data in the cloud that can interpret spatial queries and emit GeoJSON, we hope that Esri Leaflet also provides an appealing alternative to developers who love Leaflet and prefer to skip maintaining a PostGIS instance and writing their own services to execute spatial queries.

Because of Leaflet's rich plugin ecosystem Esri Leaflet users can also leverage Leaflet plugins to accent some of the features that are not implemented by Esri Leaflet. A list of good plugins can be found [in this FAQ](#what-are-some-good-leaflet-plugins) as well as the full [Leaflet plugin list](http://leafletjs.com/plugins.html).

### What are the goals of Esri Leaflet?

* To provide small reusable components for consuming Esri and ArcGIS services in Leaflet.
* To provide a solid core of utilities that can be used to help developers integrate ArcGIS Services into Leaflet
* Foster an ecosystem of plugins for consuming ArcGIS services in Leaflet. [Esri Leaflet Geocoder](https://github.com/Esri/esri-leaflet-geocoder) is the first.
* Provide wrappers for common tasks like visualizing and querying feature services.

### Can I use Esri Leaflet with Leaflet Version 1.x?

Yes! version [`2.x`](https://github.com/Esri/esri-leaflet/releases) of Esri Leaflet is compatible with Leaflet version `1.x`.  

If you'd like to continue building applications that target Leaflet `0.7.x`, please use Esri Leaflet [`1.x`](https://github.com/Esri/esri-leaflet/releases).

### How do you decide what features get included in Esri Leaflet?

* Will including the feature benefit a significant number of developers?
* Will including the feature allow for lots of new applications of Esri Leaflet?
* Will including the feature significantly impact the size of Esri Leaflet?
* How much work will it be to implement the feature?
* Are there multiple people who need or are suggesting the feature?

Features are also sometimes built out as separate plugins that rely on Esri Leaflet Core. The [Esri Leaflet Geocoder](https://github.com/Esri/esri-leaflet-geocoder) is one such plugin. 

If a feature looks like it would be beneficial, but might impact the size of the library or require a significant increase in complexity, it might work better as a plugin.

### I have an idea! What should I do?

Please [file an issue](https://github.com/Esri/esri-leaflet/issues?state=open). Issues are a great way to discuss new ideas, build consensus and talk about implementation details.

### When will you support "x"?

Depends on what "x" is. Esri Leaflet is not maintained by a dedicated team within Esri, but rather is a community supported project, so we make no guarantees regarding the availability of individual features and offer no development roadmap or product lifecycle to support planning.  In general, we are happy to receive suggestions.  Please first check to see whether an issue has already been filed to request inclusion of the feature in the [issue tracker](https://github.com/Esri/esri-leaflet/issues). Alternatively, the feature might be a [good candidate for a plugin](https://github.com/Esri/esri-leaflet/issues?labels=Plugin+Candidate&page=1&state=open).

Esri Leaflet provides generic helper methods for [making requests to ArcGIS REST APIs](http://esri.github.io/esri-leaflet/api-reference/request.html) and for [converting between ArcGIS Geometries and GeoJSON objects](http://esri.github.io/esri-leaflet/api-reference/util.html) that can be used by Leaflet. These methods can be combined to support a wide variety of services with some extra work.

### Can you implement feature "x"?

It depends if it meets the above criteria for if a feature should be included. [Filing an issue](https://github.com/Esri/esri-leaflet/issues?state=open) is a great way to get a discussion started.

### I want to contribute. How can I help?

Check out the [contributing guide](https://github.com/Esri/esri-leaflet/blob/master/CONTRIBUTING.md)!

### I built something with Esri Leaflet can I show you?

Absolutely! Share it on twitter with [@patrickarlt](http://twitter.com/patrickarlt), [@geogangster](http://twitter.com/geogangster) or [@esripdx](http://twitter.com/esripdx). You can add your project to the list in the readme too.

### I built a reusable component (layer type, api wrapper, ui control etc...) can I contribute it to Esri Leaflet?

It depends if it meets the criteria above. The feature might be a perfect fit in Esri Leaflet core or it may work better as a separate plugin. In general, we are happy to chat about it.  [Filing an issue](https://github.com/Esri/esri-leaflet/issues?state=open) is typically the best way to get the discussion started.

### Which services require authentication?

Premium Esri services like [Directions](https://developers.arcgis.com/en/features/directions/), [Geoenrichment](https://developers.arcgis.com/en/features/geo-enrichment/), and [Spatial Analysis](http://www.arcgis.com/features/features-spatial-analysis.html) all require authentication.

Esri Basemaps are free to use and do not require authentication. You can learn more about limits in the [Terms of Use FAQ](https://developers.arcgis.com/en/terms/faq/).

Geocoding is free to use (within monthly limits).  If you need to persist results in your own system you must authenticate with the service when making requests. More information about this is available in the [Esri Leaflet Geocoder summary](https://github.com/Esri/esri-leaflet-geocoder#terms-and-conditions)

Authentication is also required if you want to use ArcGIS Online services that have not been shared publicly.

Learn more about getting [tokens and authentication](https://developers.arcgis.com/authentication/index.html).

### What are some good Leaflet Plugins?

Make sure you check out the full list of [Leaflet plugins](http://leafletjs.com/plugins.html).

* [Leaflet.draw](https://github.com/Leaflet/Leaflet.draw) - Drawing handlers for Leaflet shapes.
* [Leaflet.label](https://github.com/Leaflet/Leaflet.label) - Add static text labels to the map, markers and shapes.
* [Proj4Leaflet](https://github.com/kartena/Proj4Leaflet) - Use proj4js to handle a wide variety of spatial references.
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

Esri Leaflet supports the same browsers as Leaflet http://leafletjs.com/#features with the exception of Internet Explorer 7.

### What versions of ArcGIS Server does Esri Leaflet support?

In general Esri Leaflet supports any version of ArcGIS Server that is not retired. You can see if a version of ArcGIS Server is supported on [the Product Life Cycle page](http://support.esri.com/en/Products/Enterprise/arcgis-server/ArcGIS-GIS-Server/10-5-1#product-support).

If you server is not setup for CORS (pre 10.1) you will either need to [setup CORS on your server](http://enable-cors.org/) or set the `useCORS` option to `false` when using Esri Leaflet.

ArcGIS Server 9.3 is **not** supported. There are known bugs with `L.esri.DynamicMapLayer`.

### Upgrading the version of Esri Leaflet used in my app broke everything!

The single most common breaking change that developers encounter unexpectedly is our move from expecting the urls of ArcGIS Services to be provided as a string in `Service`, `Task` and `Layer` constructors to providing them within an options object.

In Esri Leaflet 0.0.0-beta.x and 1.0.0-rc.x we instantiated `L.esri.FeatureLayer`'s like this:
```js
var myUrl = 'http://services.arcgis.com/uCX../arcgis/rest/services/yourService/FeatureServer/0';
L.esri.featureLayer(myUrl);
```
Starting with version 1.0.0 final (and including version 2.0.0 which is compatible with Leaflet's own 1.x version) the constructor should look like this:
```js
var myUrl = 'http://services.arcgis.com/uCX../arcgis/rest/services/yourService/FeatureServer/0';
L.esri.featureLayer( { 
  url: myUrl
});
```
check out the [API reference](http://esri.github.io/esri-leaflet/api-reference/layers/feature-layer.html) for more information.

### Compatibility Mode

Esri Leaflet does **not** work when IE<=11 compatibility mode is enabled. see [this issue](https://github.com/Esri/esri-leaflet/issues/972) for more info.

### TypeScript Typings

Esri Leaflet isn't a native TypeScript project, but typings can be found in [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped/pull/17864). Thank you @strajuser for this contribution!

### Deployment Plan

A paid ArcGIS Online deployment plan is only required for revenue generating applications and applications for commercial/government use. Developers building government applications that consume [open data](http://www.esri.com/software/arcgis/arcgisonline/arcgis-open-data) are _not_ obligated to purchase a deployment plan of their own if the services they consume were published using a paid ArcGIS Online subscription.