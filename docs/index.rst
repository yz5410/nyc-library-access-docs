
NYC Public Library Access and Household English Proficiency
===========================================================

**Author:** Yijin Zhu

**Course:** Columbia University, QMSS G5072 – Modern Data Structures

**Project Type:** Option B1 – Substantial Data Collection (General)

**Version:** 0.1.0

Project Overview
----------------

New York City's public libraries do much more than lend books.
For limited English-speaking households, a nearby branch can be
the place to take a free English class, get help with a form,
or find books in their own language.

This Python package builds a reproducible, tract-level dataset
that links the share of limited English-speaking households to
the nearest eligible public library, allowing users to explore
whether language needs and library accessibility line up across
the five boroughs of New York City.

Research Question
-----------------

Are census tracts with higher shares of limited English-speaking
households located farther from their nearest public library
in New York City?

Package Features
----------------

* Automated data collection from four public data sources.
* API requests, pagination, and local data caching.
* Data cleaning and household language share calculation.
* Automated library coverage validation using IMLS data.
* One-to-one census tract integration through GEOID matching.
* Spatial distance calculations using GeoPandas.
* A bundled dataset containing 2,327 census tracts and 14 variables.
* A reproducible data collection and processing pipeline.
* Unit and integration testing with pytest.

Dataset at a Glance
-------------------

.. list-table::
   :header-rows: 1
   :widths: 65 35

   * - Metric
     - Value
   * - Census tracts
     - 2,327
   * - Analytical sample
     - 2,231
   * - Eligible public library locations
     - 214
   * - Dataset variables
     - 14
   * - Boroughs covered
     - 5
   * - Original data sources
     - 4
   * - Mean library distance (analytical sample)
     - 701.54 meters
   * - Median library distance (analytical sample)
     - 647.01 meters

Quick Start
-----------

The packaged dataset can be loaded without an API key or an
internet connection after installation.

.. code-block:: python

   from nyc_library_access_zhu_yijin import load_dataset

   df = load_dataset()

   print(df.shape)
   print(df.head())

The expected dataset shape is ``(2327, 14)``.

Users can also rebuild the dataset from the original data sources.

.. code-block:: python

   from nyc_library_access_zhu_yijin import run_pipeline

   df = run_pipeline(
       raw_dir="data/raw",
       output_dir="data/processed"
   )

A Census API key is required when downloading uncached ACS data.
Previously downloaded source files are reused when available.

Data Sources
------------

The package integrates four public data sources:

* `American Community Survey 2018–2022, Table B16002 <https://api.census.gov/data/2022/acs/acs5/groups/B16002.html>`_
* `NYC Facilities Database <https://data.cityofnewyork.us/City-Government/Facilities-Database/ji82-xba5>`_
* `2022 TIGER/Line Census Tract Boundaries <https://www2.census.gov/geo/tiger/TIGER2022/TRACT/tl_2022_36_tract.zip>`_
* `IMLS Public Libraries Survey <https://www.imls.gov/research-evaluation/data-collection/public-libraries-survey>`_ (FY2023)

The IMLS dataset serves as an independent reference for evaluating
the spatial coverage of the NYC Facilities Database.

Preliminary Findings
--------------------

The results point in the opposite direction from the original
hypothesis. Census tracts with higher shares of limited
English-speaking households are approximately 62 meters closer
to their nearest eligible public library on average than tracts
with lower shares.

However, the Pearson correlation is -0.0808, indicating a very
weak negative linear relationship.

Geographic proximity does not necessarily imply better access
to multilingual resources, English language programs, or other
library services.

Testing and Reproducibility
---------------------------

The package has been tested using pytest.

* 29 tests passed.
* 0 tests failed.
* 90% statement coverage in the local testing environment.
* The rebuilt dataset successfully reproduced the original notebook dataset.
* Maximum difference in library distances: 0.0 meters.
* Maximum difference in household shares: 0.0.

The full cached pipeline test is skipped when the required
raw data files are unavailable.

Limitations
-----------

The dataset measures straight-line distances from geometric
census tract centroids rather than actual walking distances or
travel times.

Other limitations include differences in data collection periods,
unresolved library coordinate and address differences, small
household denominators, and the absence of ACS margins of error.

The dataset does not measure multilingual library services,
opening hours, or actual library usage. The analysis is
descriptive rather than causal.

Documentation
-------------

.. toctree::
   :maxdepth: 2
   :caption: Contents

   usage
   dataset
   api/modules

License
-------

The source code is licensed under the MIT License.

The original data remain subject to the terms and conditions
of their respective providers.

Indices and Tables
------------------

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
