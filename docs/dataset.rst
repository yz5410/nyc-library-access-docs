Dataset Documentation
=====================

Dataset Overview
----------------

The NYC Public Library Access dataset combines household
language estimates, public library locations, and census tract
boundaries across the five boroughs of New York City.

.. list-table::
   :header-rows: 1
   :widths: 60 40

   * - Attribute
     - Value
   * - Geographic coverage
     - New York City
   * - Unit of analysis
     - Census tract
   * - Total observations
     - 2,327
   * - Number of variables
     - 14
   * - Eligible library locations
     - 214
   * - Analytical sample
     - 2,231
   * - File format
     - CSV
   * - Distance unit
     - Meters
   * - Projected CRS
     - EPSG:32618


Data Sources
------------

American Community Survey
~~~~~~~~~~~~~~~~~~~~~~~~~

* Source: U.S. Census Bureau.
* Dataset: ACS 2018–2022 five-year estimates.
* Table: B16002.
* Format: JSON API.
* Purpose: household language and limited English-speaking
  household estimates.
* `Source documentation <https://api.census.gov/data/2022/acs/acs5/groups/B16002.html>`_.


NYC Facilities Database
~~~~~~~~~~~~~~~~~~~~~~~

* Source: NYC Open Data.
* Dataset: Facilities Database (FacDB).
* Format: Socrata JSON API.
* Retrieval date: December 14, 2026.
* Purpose: public library names, locations, operators,
  and facility characteristics.
* `Source documentation <https://data.cityofnewyork.us/City-Government/Facilities-Database/ji82-xba5>`_.


TIGER/Line Census Tract Boundaries
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Source: U.S. Census Bureau.
* Geographic reference year: 2022.
* Format: ZIP / Shapefile.
* Purpose: census tract boundaries and geometric centroids.
* `Download source <https://www2.census.gov/geo/tiger/TIGER2022/TRACT/tl_2022_36_tract.zip>`_.


IMLS Public Libraries Survey
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Source: Institute of Museum and Library Services.
* Reference period: FY2023.
* Format: ZIP / CSV.
* Purpose: independent library coverage validation.
* `Source documentation <https://www.imls.gov/research-evaluation/data-collection/public-libraries-survey>`_.


Data Dictionary
---------------

.. list-table::
   :header-rows: 1
   :widths: 32 15 53

   * - Variable
     - Type
     - Description
   * - ``geoid``
     - String
     - Unique 11-digit census tract identifier.
   * - ``borough``
     - String
     - NYC borough of the census tract.
   * - ``total_households``
     - Integer
     - Estimated total number of households.
   * - ``limited_english_households``
     - Integer
     - Estimated number of limited English-speaking households.
   * - ``limited_english_share``
     - Float
     - Proportion of limited English-speaking households,
       ranging from 0 to 1.
   * - ``centroid_latitude``
     - Float
     - Latitude of the geometric census tract centroid.
   * - ``centroid_longitude``
     - Float
     - Longitude of the geometric census tract centroid.
   * - ``library_id``
     - String
     - FacDB identifier of the nearest eligible library.
   * - ``nearest_library``
     - String
     - Name of the nearest eligible public library.
   * - ``library_system``
     - String
     - Library operating organization.
   * - ``library_borough``
     - String
     - Borough where the nearest library is located.
   * - ``library_latitude``
     - Float
     - Latitude of the nearest library.
   * - ``library_longitude``
     - Float
     - Longitude of the nearest library.
   * - ``distance_m``
     - Float
     - Straight-line distance from the census tract centroid
       to the nearest eligible library, in meters.

Latitude and longitude variables use geographic coordinates
in decimal degrees (EPSG:4326).

Missing values in ``limited_english_share`` represent census
tracts with zero households.


Data Processing Methodology
---------------------------

ACS Household Language Data
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Data are collected through the Census API for the five
New York City counties.

The total household estimate is obtained from
``B16002_001E``. The 12 limited English-speaking household
estimates are summed across language categories.

The household share is calculated by dividing the estimated
number of limited English-speaking households by the total
number of households.

When the denominator is zero, the household share is
recorded as a missing value.

The 11-digit GEOID is constructed from:

* Two-digit state FIPS code.
* Three-digit county FIPS code.
* Six-digit census tract code.


Public Library Selection
~~~~~~~~~~~~~~~~~~~~~~~~

FacDB records are initially filtered to facilities classified
as ``PUBLIC LIBRARY``.

The data collection process uses API pagination and checks
facility identifiers, geographic coordinates, and duplicate
records.

Twelve facilities are excluded from the original 226 public
library records based on the project's definition of eligible
library locations.

.. list-table::
   :header-rows: 1
   :widths: 70 30

   * - Exclusion Category
     - Records
   * - Separate learning centers
     - 5
   * - Mobile library
     - 1
   * - Future library location
     - 1
   * - Specialized research libraries
     - 2
   * - Specialized historical collection
     - 1
   * - Specialized youth facilities
     - 2
   * - Total excluded
     - 12

The final spatial analysis includes 214 eligible library
locations.

Fixed-location pop-up libraries are retained when they
appear in the FacDB data snapshot.

The facility-specific exclusion rules are documented in
``config.py`` and exported to ``excluded_libraries.csv``.


Library Locations by Borough
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 40 20 20 20

   * - Borough
     - Original
     - Excluded
     - Final
   * - Bronx
     - 35
     - 0
     - 35
   * - Brooklyn
     - 68
     - 7
     - 61
   * - Manhattan
     - 42
     - 2
     - 40
   * - Queens
     - 67
     - 3
     - 64
   * - Staten Island
     - 14
     - 0
     - 14
   * - Total
     - 226
     - 12
     - 214


Automated Library Coverage Validation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The IMLS Public Libraries Survey is used as an independent
reference dataset for checking the spatial coverage of FacDB.

The validation process:

#. Retains NYC central and branch libraries from IMLS.
#. Excludes mobile library outlets.
#. Checks geographic coordinates and outlet identifiers.
#. Projects both datasets to EPSG:32618.
#. Performs bidirectional nearest-neighbor comparisons.
#. Identifies nearby candidates within 150 meters.

.. list-table::
   :header-rows: 1
   :widths: 30 17 17 17 19

   * - Comparison
     - Checked
     - Nearby
     - Review
     - Rate
   * - IMLS to FacDB
     - 216
     - 208
     - 8
     - 96.30%
   * - FacDB to IMLS
     - 226
     - 212
     - 14
     - 93.81%

Validation is conducted before the twelve project-specific
FacDB facility exclusions.

The 150-meter threshold identifies nearby candidates rather
than confirmed library identities.

Unmatched records are exported for further review. They are
not automatically added to or removed from the final library
dataset.


Data Integration
~~~~~~~~~~~~~~~~

ACS household data and TIGER/Line census tract boundaries
are merged using the 11-digit GEOID.

The merge is validated as a one-to-one relationship.

Both source datasets contain 2,327 NYC census tracts.
All GEOIDs match successfully, and the merged dataset
retains all 2,327 observations.


Spatial Distance Calculation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Census tract polygons and eligible library locations are
projected to EPSG:32618 (WGS 84 / UTM zone 18N).

Geometric census tract centroids are calculated from
the projected polygons.

A nearest-neighbor spatial join identifies the closest
eligible public library for each tract centroid.

The search is not restricted by borough boundaries.

Distances are measured in meters. If multiple libraries
have exactly the same minimum distance, facility
identifiers are used to resolve the tie deterministically.


Data Processing Summary
-----------------------

.. list-table::
   :header-rows: 1
   :widths: 60 20 20

   * - Processing Step
     - Input Rows
     - Output Rows
   * - ACS data collection
     - N/A
     - 2,327
   * - TIGER/Line NYC filtering
     - 5,411
     - 2,327
   * - FacDB library classification
     - 254
     - 226
   * - FacDB facility exclusion
     - 226
     - 214
   * - IMLS New York State filtering
     - 17,586
     - 1,083
   * - IMLS NYC filtering
     - 1,083
     - 224
   * - IMLS fixed outlet selection
     - 224
     - 216
   * - ACS and TIGER/Line integration
     - 2,327 + 2,327
     - 2,327
   * - Nearest-library spatial join
     - 2,327
     - 2,327
   * - Analytical sample selection
     - 2,327
     - 2,231


Data Quality
------------

.. list-table::
   :header-rows: 1
   :widths: 70 30

   * - Quality Check
     - Result
   * - Unique GEOIDs
     - 2,327
   * - Duplicate GEOIDs
     - 0
   * - ACS and TIGER/Line merge rate
     - 100%
   * - Missing nearest library identifiers
     - 0
   * - Missing library distances
     - 0
   * - Negative library distances
     - 0
   * - Missing household shares
     - 96
   * - Household shares outside 0–1
     - 0

The complete dataset retains all census tracts, including
the 96 tracts with zero households.

The analytical sample excludes those tracts when calculating
household language summaries and correlations.


Preliminary Findings
--------------------

.. list-table::
   :header-rows: 1
   :widths: 70 30

   * - Metric
     - Result
   * - Analytical sample
     - 2,231
   * - Mean distance
     - 701.54 m
   * - Median distance
     - 647.01 m
   * - Median limited English household share
     - 10.41%
   * - Pearson correlation
     - -0.0808
   * - Higher-share group mean distance
     - 670.49 m
   * - Lower-share group mean distance
     - 732.62 m
   * - Mean distance difference
     - -62.12 m

The results point in the opposite direction from the original
hypothesis, although the relationship is very weak.

Geographic proximity alone cannot establish whether communities
with greater language needs receive better library services.


Limitations
-----------

Straight-Line Distance
~~~~~~~~~~~~~~~~~~~~~~

Distances are measured in a straight line rather than as
walking distances or travel times. Rivers, highways, bridges,
and other physical barriers are not considered.


Geometric Centroids
~~~~~~~~~~~~~~~~~~~

Each census tract is represented by its geometric center,
rather than a population-weighted centroid. In large tracts
containing parks or industrial land, the centroid may not
represent where households actually live.


Different Data Periods
~~~~~~~~~~~~~~~~~~~~~~

The ACS data cover 2018–2022, tract boundaries are from 2022,
the IMLS survey is from FY2023, and FacDB is a 2026 snapshot.

Libraries may relocate, temporarily close, or open new
locations between these periods.


Coordinate and Address Differences
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Some libraries appear at different coordinates or addresses
in the FacDB and IMLS datasets.

The independent spatial validation provides a useful coverage
check but does not establish exact agreement between records.


Small Household Denominators
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Some census tracts contain very few households. For example,
one Queens tract has a limited English-speaking household
share of 100%, based on only four households.

The current dataset does not include ACS margins of error,
so statistical uncertainty is not explicitly measured.


Library Services
~~~~~~~~~~~~~~~~

The dataset does not measure opening hours, multilingual
collections, English language programs, or actual library usage.


Descriptive Analysis
~~~~~~~~~~~~~~~~~~~~

The analysis does not control for population density or
other neighborhood characteristics.

The tract-level results cannot establish individual-level
relationships or causal effects.


Data Availability and License
-----------------------------

The final dataset is bundled with the Python package and
can be accessed using the ``load_dataset()`` function.

The original data remain subject to the terms and conditions
of their respective providers.

The package source code is licensed under the MIT License.
