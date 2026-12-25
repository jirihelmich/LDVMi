LDVMi
==========

> **This project is no longer maintained.** The last development took place in July 2016 and the code is kept for
> reference only. For a related project from the LinkedPipes family, see
> [LinkedPipes Applications](https://github.com/linkedpipes/applications).
>
> **Do not expose this application to the internet.** See [Security](#security).

This project is developed as a replacement for visualization parts in Payola project. Its goal is to provide better reliability, scalability and resolve some issues which cannot be easily resolved Payola due to its architecture.

Based on LDVM principles, it enables a user to visualize data in their dataset while it automatically offers list of suitable visualizers.

- [User Guide](doc/UserGuide.md)
- Original about page (may no longer be available): http://ldvm.net
- Original live demo (may no longer be available): http://ldvm.opendata.cz

It provides those visualization techniques:
- DataCube
- OpenLayers WKT multipolygon
- Treemap
- GoogleMaps

Implemented analyzers:
- RUIAN geocoder
- SPARQL Query
- UNION
- RUIAN Geocoder [CZ]

It also provides a simple JSON API in order to allow creating datasources and visualizations automatically by 3rd party software.

## Security

Known issues that will not be fixed:

- `application.secret` in `src/conf/application.conf` is public and `src/conf/prod.conf` does not override it. Anyone
  who knows it can forge a session cookie, including one of an administrator. Any running instance must use its own
  secret.
- `src/app/Global.scala` disables TLS certificate validation for `HttpsURLConnection`.
- The older API (`/api/v1/...`) does not require authentication, including the endpoints that upload data and register
  data sources by URL.
- Some SPARQL queries are built from request values without escaping.
- The dependencies date from 2016 or earlier and contain known vulnerabilities.

## Running the app

These are the original instructions from 2016. They rely on discontinued tools (Typesafe Activator) and on Play 2.3,
Scala 2.11 and Java 7/8, and have not been verified since. Run the app only locally.

- download Typesafe Activator at https://www.typesafe.com/get-started
- clone the project
- in the `src` folder execute `activator run` (you need to have activator in your PATH)
- if you don't have any SPARQL endpoint running at `http://localhost:8890/sparql`, you may need to change the configuration in order to have everything running smoothly (e.g. pipeline execution, creating a datasource from TTL, ...)

## Authors & License

© Copyright 2014 - 2015

### Project lead

- [Jirka Helmich](https://github.com/jirihelmich)
- [Jakub Klímek](https://github.com/jakubklimek)
- [Martin Nečaský](http://www.ksi.mff.cuni.cz/~necasky)
