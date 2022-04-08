
### Single Page Application

The main requirement for the second phase is the delivery of a [Single Page Application (SPA)](https://developer.mozilla.org/en-US/docs/Glossary/SPA) to provide a Web User Interface to the `GET` operations developed in the first phase.

In this repository there are two examples of simple Single Page Applications:
1. [A simple one](https://github.com/isel-leic-ls/2122-2-common/tree/main/static-content/spasimple)
2. [One more complete using a router](https://github.com/isel-leic-ls/2122-2-common/tree/main/static-content/sparouter)

To see these two examples working, you must launch the HTTPServer application on `file pt.isel.ls.http.HttpServer.kt` and go to the following URI on your web browser: `http://localhost:9000/`

Note that the routes in `file pt.isel.ls.http.HttpServer.kt` have been updated.

The UI responses for any successful requests, must comply to the following:

* When the corresponding API response contains an array, the HTML view must include a link to each element detail.
For instance, the HTML generated on a successful `GET` to `/users` must include links to each user's details.

* All HTML views must contain links required to ensure the navigability defined in the following graph:

![Link graph](https://docs.google.com/drawings/d/e/2PACX-1vQHV55uw7PGr1RPS4rTHbKlJ2k9bXOdPVbWT821d3c2EA5dcMd54s74J0Gx3M_W3OyiL_ws53rkucuX/pub?w=802&h=553)

(Click [here](https://docs.google.com/drawings/d/e/2PACX-1vQHV55uw7PGr1RPS4rTHbKlJ2k9bXOdPVbWT821d3c2EA5dcMd54s74J0Gx3M_W3OyiL_ws53rkucuX/pub?w=1202&h=830) for a bigger picture)

* All views must include links to `home`, `users`, `sports`, `routes` and `activities`.

## Report ##

The technical report created for phase 1 should be updated and/or extended with the relevant technical information.
The sections developed for phase 1 can be improved or changed.
There should **not** be a separate report for phase 2.
The goal is to have a single report, updated through all the project phases.

There isn't any template for phase 2.

## Delivery date ##

The phase 2 must be delivered until the end of week 8 (April 30), through the creation of the 0.2.0 tag on the group´s GitHub repository.
