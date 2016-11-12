# How the app works (<2.0.0)

![The layout of the app](https://raw.githubusercontent.com/esphen/RESTED/next/doc/layout_of_app.png)

This is the app. Don't freak out quite yet, it's really quite easy.

The entire app is an [angular.js](https://angularjs.org/) webapp in a privileged context (this means we can get around [Same Origin policy](https://en.wikipedia.org/wiki/Same_origin_policy) and the likes). All the code is in the [data](https://github.com/esphen/RESTED/tree/master/data) folder, and from now on, I will refer everything relative from that folder.

It is bootstrapped from a `<script>` tag in [rested.html](https://github.com/esphen/RESTED/blob/master/data/rested.html) called [js/app.js](https://github.com/esphen/RESTED/blob/master/data/js/app.js). After this, it cascades down the scopes, beginning with [js/controllers/root.js](https://raw.githubusercontent.com/esphen/RESTED/master/data/js/controllers/root.js). After this, we are in angular territory.

RootCtl is the master of a view called [views/main.html](views/main.html). In this view you can see the logic forks in three, and these three are:

* [js/directives/collections.js](https://github.com/esphen/RESTED/blob/master/data/js/directives/collections.js) - The left section of the app; where the collections of the user is stored.
* [js/directives/request.js](https://github.com/esphen/RESTED/blob/master/data/js/directives/request.js) - The right section in the app; where the user sends requests to servers.
* [js/directives/modal.js](https://github.com/esphen/RESTED/blob/master/data/js/directives/modal.js) - The directives that handles any and all modal dialogues.

This is the basic structure of the app. See, pretty basic!

There are also some other things in there like services and filters, which you should know pretty well if you know angular. If not, there is plenty of guides online with how to use filters and services.

## Database

The collections, options and url parameters are stored in [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API), and thus persisted to the browser's storage. I've tried to make it a bit simpler than the raw IndexedDB API, look at [js/services/db.js](https://github.com/esphen/RESTED/blob/master/data/js/services/db.js). It has three collections, `collections`, `variables` and `options`, and they all have get, add, set and delete.

For an example of IndexedDB, see [js/services/collection.js](https://github.com/esphen/RESTED/blob/master/data/js/services/collection.js).