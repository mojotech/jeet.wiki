For older versions, Ember adds `<script>` tags before and after elements.

Jeet operates by assigning `.foo:last-child { margin-right: 0; }` to some things.

As a result, Ember's DOM manipulation causes Jeet not to work.

In order to fix this, you can either do `.foo:last-of-type { margin-right: 0; }` explicitly, or assign a `.last` class to the last element and give it a `margin-right` of `0`.

~~In the near future, [HTMLBars](https://github.com/tildeio/htmlbars) aims to change the way Ember manipulates the DOM, so we shouldn't have to worry about this anymore.~~

**Update** Ember now supports Metal Views https://github.com/emberjs/ember.js/pull/5432 which fixes this.