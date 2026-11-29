Change log for dserver-dependency-graph-plugin
==============================================

0.5.0 (30Nov26)
---------------

* **Breaking:** Dropped support for Python 3.7–3.9; minimum is now Python 3.10.
* **Breaking:** The default dependency key ``readme.derived_from.uuid`` is
  now ``readme_parsed.derived_from.uuid``; ``readme`` is stored as a string
  and could not be traversed. ``readme_parsed`` is written by
  ``dserver-search-plugin-mongo`` >= 0.5.0, so datasets registered earlier
  must be re-registered. Adjust ``DSERVER_DEPENDENCY_KEYS`` if you set it to
  ``readme.*`` keys.
* **Breaking:** ``DSERVER_DYNAMIC_DEPENDENCY_KEYS`` is now off by default.
  When it is off, the dependency keys sent with ``POST /graph/uuids/<uuid>``
  are ignored and the server defaults are used. Keys containing ``$`` are
  rejected (400).
* **Breaking:** Removed ``DSERVER_FORCE_REBUILD_DEPENDENCY_VIEW``,
  ``DSERVER_MONGO_DEPENDENCY_VIEW_PREFIX``,
  ``DSERVER_MONGO_DEPENDENCY_VIEW_BOOKKEEPING`` and
  ``DSERVER_MONGO_DEPENDENCY_VIEW_CACHE_SIZE``.
* Graphs are explored level by level with indexed queries on the dataset
  collection, instead of MongoDB views over the whole collection. Requests
  no longer recompute all dependencies, no longer fail for large collections
  (16 MB document limit), and no longer create views. Leftover ``dep:...``
  views and the ``dep_views`` collection can be dropped.
* Indexes on ``uuid`` and the dependency keys are created at startup. If
  creating them fails, for example because of missing privileges, a warning is
  logged and queries are slower.
* Only datasets the user may search are traversed: a hidden dataset no
  longer connects visible ones, and ``derived_from`` lists only datasets in
  the response.
* ``derived_from`` lists each parent once, also when a dependency is
  recorded under several keys.
* New ``DSERVER_DEPENDENCY_GRAPH_MAX_SIZE`` (default 1000): exploration stops
  at this many datasets and the result is truncated.
* Responses include ``uploaded_by`` and ``uploaded_at`` where the dataset
  has them (recorded by dservercore >= 0.23.0).
* ``MONGO_URI``, ``MONGO_DB`` and ``MONGO_COLLECTION`` are now read by the
  plugin itself and obfuscated in the ``/config/info`` response. The
  dependency on ``dserver-direct-mongo-plugin`` was removed.
* Requires ``dservercore>=0.22.0`` (the plugin uses dservercore's
  authentication helpers, which were added in 0.22.0) and ``pymongo``.
* Build system changed from ``setuptools`` to ``hatchling`` with ``hatch-vcs``;
  the version is still derived from git tags.

0.4.2 (13Oct25)
---------------

* Switched from stndard flask JWT authentication to customized dserver authntication

0.4.1 (9Jul24)
---------------

* Automated github release creation

0.4.0 (13Jun24)
---------------

* Exchanged ``dtool-lookup-server`` dependency for ``dservercore``

0.3.0 (07Jun24)
---------------

* Added ``CHANGELOG.rst``.
* Rebranded from ``dtool-lookup-server-`` prefix to ``dserver-`` prefix.
* Adapted to match remodeled dserver REST API.
