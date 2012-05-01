## Introduction

Aggregation is the process of summing over several entries to get a total. For example all spending by Entity X with Entity Y in a given year (or over all time).

An aggregation is defined by two attributes:

* A Filter: a filter to select the set of entries to aggregate over
* Axes: a list of dimensions to group over

All dimensions (fields/attributes) ''not'' in the Filter or Axes lists will be summed over.

To give an example. Suppose entries look like:
{| border="1" style="text-align:center;"
|| ID || A  || B  || C  || Amount
|-
|| 1  || a1 || b1 || c1 || 1
|-
|| 2  || a1 || b1 || c2 || 2
|-
|| 3  || a1 || b2 || c1 || 1
|-
|| 4  || a2 || b1 || c1 || 3
|}

Then an aggregation with:

* Filter: A=a1
* Axes: B

Will generate a result:

{| border="1" style="text-align:center;"
|| ID || A  || B  || C  || Amount
|-
||  - || a1 || b1 || __SUM__  || 3
|-
||  - || a1 || b2 || __SUM__  || 1
|}

## API

The aggregator is accessible both internally as an API and externally via HTTP. 

* The external (HTTP) API is documented on [http://openspending.org/api http://openspending.org/api].
* The internal (Python) API is more powerful and as of yet only documented [https://bitbucket.org/okfn/wdmmg/src/tip/wdmmg/lib/aggregator.py#cl-157 in the source code]. As a general guideline for use: 
** The central call is aggregate(dataset, include, axes, time_axis, ad_hoc):
*** dataset - a Dataset object representing the dataset of interest. 
*** include - rules for including entries. This is a mongo filter statement. A entry will be excluded unless the value matches filter specified.
*** axes - list of dimension names of the desired axes of the pivot table. Do not include 'time.*', which is treated specially.
*** time_axis - the name of the time axis to be used.
*** ad_hoc - whether to run a given aggregation as an ad-hoc query or create pre-aggregations on the fly.
** Calling aggregate() will yield a result object with the resulting matrix as a property. The result object can further be used to normalize the result in some way (e.g. by dividing it by a given statistic). 
*** Inspect the wdmmg.lib.aggregator.Results class for more details. 
** If your aggregation is relatively predictable (e.g. dimensions do not change but filter criteria do), consider using pre-aggregation by calling compute_aggregations(dataset, dimensions) before run-time (e.g. in the loader) or by passing ad_hoc=False into the aggregate() function (which will lazily generate pre-aggregations and thus be heavily delayed on the first call - use with care!). If a pre-aggreagtion is available for the given set of axes, it will be used irrespectively of whether the ad_hoc flag was set or not. 

## Pre-Aggregation

Doing aggregations 'on-the-fly' on a large subset of a dataset (e.g. 200000 rows) can be very slow. Thus some form of caching or pre-aggregation is required.

It is also useful to 'reify' aggregations (i.e. create domain objects for those aggregations that have an identifier) so that they can be referred to in the system -- for example for commenting, searching etc. Again this requires pre-aggregation.

### Implementation

* The result of specific calls to the aggregate() function are cached using the normal beaker cache mechanism. 
* The result of an aggregation over a given set of pre-defined dimensions is re-introduced into the entries table as synthetic entries. These pre-aggregated entries are less specific than the source entries and marked as aggregations (field is_aggregate = True).
** Example: A dataset contains the field "cofog1.name" on all its 2000 entries. These contain the [[COFOG]] classifications of each entry, i.e. a string between "0" and "9". Pre-aggregation over this axis yields ten new entries, each marked as an aggregate and their amounts the sum of all entries with the indicated "cofog1.name" value. 
** Note: On pre-aggregation, fields that are common to all entries in the source set are retained. If, in the above example, all entries marked "cofog1.name" have the same "from.name", then this field will still be set in the resulting synthetic entry. If, on the other hand, these entries have differing values for "to.name", that field will be dropped.

### Why we don't do full pre-aggregation

The ideal case for pre-aggregation would be the complete generation of synthetic entries for any combination of axes to break down by. Each dataset has a certain number of keys per entry (normally 10-20), and this would mean computing the set of all sorted combinations of these keys. 

For a dataset of 58k entries (CRA2010), a single full aggregation of all entries along any number of axis requires (rough figures for this argument's sake): 
* 7 seconds if aggregation of numbers alone is performed within a MongoDB aggregation. 
* 10 seconds if aggregation of numbers alone is performed within Python. 
* 70-80 seconds for aggregation and simultaneous creation of synthetic entries (with common keys) in Python. This is more costly as it requires at least a shallow comparison of each entry with the remaining subset of common fields in the result entry.
* 110-140 seconds for aggregation and simultaneous creation of synthetic entries (with common keys) in a MongoDB aggregation. 

Since we do want the generated entries to retain the common properties of their source objects, we have to choose either of the latter options. With a cost of about a minute per aggregation, calculating a full aggregation for a dataset would take a fairly long time. We might want to do this as a background job at a later stage, but currently the cost of doing it is higher than the expected gain in performance on arbitrary aggregation queries. 

As a workaround, the views mechanism does create pre-aggregations for all queries required to generate a given view, so that all treemaps and data tables are based on pre-aggregated data.
