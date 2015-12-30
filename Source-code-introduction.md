The application is based on [React](https://facebook.github.io/react/) and the [Flux](http://facebook.github.io/flux/) paradigm (making use of the [Fluxxor](http://fluxxor.com/) library). To understand the code base of this project, it's best to familiarise yourself with these first.

## Brief overview of the Component Registry front end sources

The application uses **Grunt** for build automation. The main 'build' task calls **Webpack** with one out of two configurations (development or distribution). This results in a single `main.js` script file that is loaded by an HTML wrapper page `index.html`.

The application's **primary entry point** is `app.jsx` (as specified in the webpack config). This script sets up **Fluxxor** (registers the stores and actions) and React Router, and finally bootstraps the application by rendering the router component into the container element.

The **router** definition (using [React Router](https://github.com/rackt/react-router)) provides a hierarchy that has the `Main` component at the root, which has the page header, login controls and a container for errors and other messages, and two 'child' routes `Browser` and `Editor`. The `components directory has two subdirectories with dedicated React components for these two application modes in addition to a number of general/shared components including a set of components that provide the parts of the data grid used in both the browser and the editor. See [Architecture](Architecture) for an overview of the complete component hierarchy.

A few components (Main, Browser, Editor and ComponentDetailsPanel) receive state directly from one or more **stores** (see [Stores](Stores)) by means of the Fluxxor [StoreWatchMixin](http://fluxxor.com/documentation/store-watch-mixin.html). The stores are defined in the `stores` directory and listen to events dispatched by the actions defined in the scripts in the `actions` directory.

All other React components, except for a few 'standalone' helper components, have a state that is fully determined by the properties passed down from their parent components, ultimately derived from the state as represented in the stores.

Some React components have shared functionality by means of custom **mixins**, which can be found in the `mixins` directory.