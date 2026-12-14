Package Usage
=============

Installation
------------

Requirements
~~~~~~~~~~~~

* Python 3.13 or later
* pandas
* requests
* geopandas
* shapely
* pyproj

Installation from Source
~~~~~~~~~~~~~~~~~~~~~~~~

From the project directory, run:

.. code-block:: bash

   uv sync

Installation from TestPyPI
~~~~~~~~~~~~~~~~~~~~~~~~~~

After the package is published, install the dependencies
from the official PyPI repository:

.. code-block:: bash

   python -m pip install pandas requests geopandas shapely pyproj

Then install the package from TestPyPI:

.. code-block:: bash

   python -m pip install --index-url https://test.pypi.org/simple/ --no-deps nyc-library-access-zhu-yijin==0.1.0


Loading the Dataset
-------------------

The packaged dataset can be loaded without an API key or
an internet connection after installation.

.. code-block:: python

   from nyc_library_access_zhu_yijin import load_dataset

   df = load_dataset()

   print(df.shape)
   print(df.head())

The expected dataset shape is ``(2327, 14)``.

Each row represents one census tract in New York City.


Exploring the Dataset
---------------------

Inspect the available variables:

.. code-block:: python

   df.info()
   df.describe()

Check missing values:

.. code-block:: python

   df.isna().sum()

The complete dataset includes 96 census tracts with zero
households. Their limited English-speaking household shares
are recorded as missing values.

Create an analytical sample:

.. code-block:: python

   analysis_df = df.dropna(
       subset=["limited_english_share", "distance_m"]
   ).copy()

   print(len(analysis_df))

The expected analytical sample contains 2,231 census tracts.


Comparing Boroughs
------------------

Calculate summary statistics for the five NYC boroughs:

.. code-block:: python

   borough_summary = analysis_df.groupby("borough").agg(
       census_tracts=("geoid", "count"),
       mean_limited_english_share=("limited_english_share", "mean"),
       mean_distance_m=("distance_m", "mean"),
       median_distance_m=("distance_m", "median")
   )

   print(borough_summary.round(3))


Household Language and Library Accessibility
--------------------------------------------

Calculate the Pearson correlation between household language
shares and library distances:

.. code-block:: python

   correlation = analysis_df["limited_english_share"].corr(
       analysis_df["distance_m"]
   )

   print(round(correlation, 4))

The correlation in the bundled dataset is approximately -0.0808.


Rebuilding the Dataset
----------------------

Census API Key
~~~~~~~~~~~~~~

A Census API key is required when downloading uncached ACS data.

Request a free API key from the
`Census API key signup page <https://api.census.gov/data/key_signup.html>`_.

Set the API key as an environment variable:

.. code-block:: bash

   export CENSUS_API_KEY="YOUR_API_KEY"

API keys should never be hardcoded into Python scripts,
notebooks, or public repositories.

Running the Complete Pipeline
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   from nyc_library_access_zhu_yijin import run_pipeline

   rebuilt = run_pipeline(
       raw_dir="data/raw",
       output_dir="data/rebuilt"
   )

   print(rebuilt.shape)

The pipeline performs six main steps:

#. Collect source datasets.
#. Clean and transform the raw data.
#. Validate library coverage and apply facility exclusions.
#. Integrate ACS data and census tract boundaries.
#. Calculate nearest-library distances.
#. Export the final dataset and validation reports.

Previously downloaded files are reused when available.

The package implements request timeouts, HTTP error handling,
API pagination, and local caching. Automatic request retries
are not currently implemented.


Pipeline Outputs
----------------

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - Output File
     - Description
   * - ``nyc_library_access.csv``
     - Final tract-level dataset.
   * - ``library_validation_summary.csv``
     - Bidirectional library coverage validation results.
   * - ``imls_unmatched.csv``
     - IMLS records requiring further review.
   * - ``facdb_unmatched.csv``
     - FacDB records requiring further review.
   * - ``cleaned_libraries.csv``
     - Eligible library locations.
   * - ``excluded_libraries.csv``
     - Excluded facilities and exclusion reasons.


Reproducibility
---------------

When the original cached source files are available,
the pipeline reproduces the bundled research dataset.

The original and rebuilt datasets can be compared using:

.. code-block:: python

   import pandas as pd

   original = load_dataset()

   rebuilt = pd.read_csv(
       "data/rebuilt/nyc_library_access.csv",
       dtype={"geoid": str, "library_id": str}
   )

   pd.testing.assert_frame_equal(
       original,
       rebuilt,
       check_dtype=False,
       check_exact=False,
       rtol=1e-9,
       atol=1e-8
   )

In the original project environment, this comparison passed,
with zero differences in library distances and household shares.

New downloads from live data sources may produce different
results because facility records can change over time.


Running Tests
-------------

Run the test suite from the project directory:

.. code-block:: bash

   uv run pytest -v

Generate a coverage report:

.. code-block:: bash

   uv run pytest --cov=nyc_library_access_zhu_yijin --cov-report=term-missing --cov-report=html

The original local test results were:

* 29 passed tests.
* 0 failed tests.
* 90% statement coverage.

The cached pipeline integration test is skipped when the
required source files are unavailable.


Jupyter Notebooks
-----------------

The project includes two Jupyter notebooks:

* ``notebooks/nyc_library_access.ipynb``:
  data collection, processing, validation, and exploratory analysis.
* ``notebooks/package_vignette.ipynb``:
  examples of how to use the Python package.

For detailed function documentation, see :doc:`api/modules`.
