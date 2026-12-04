---

copyright:
  years: 2023, 2026
lastupdated: "2026-12-04"

keywords: direct link, route filter, route filtering examples, import route filter, export route filter, prefix matching, GE, LE, minimum matching length, maximum matching length

subcollection: dl

---

{{site.data.keyword.attribute-definition-list}}

# Route filtering examples for {{site.data.keyword.dl_short}}
{: #route-filtering-examples}

Review examples of how a direct link matches import and export route filters, including advanced prefix matching with minimum (GE) and maximum (LE) lengths.
{: shortdesc}

A direct link evaluates each route against its import or export route filters in list order. The first filter that matches the route determines whether the route is permitted or denied. If no filter matches, the default import or default export filter applies. For the concepts behind these examples, see [About route filtering for a direct link](/docs/dl?topic=dl-filter-routes).

## How does a direct link match route filters?
{: #matching-filter}

The examples in this section use the following gateway setup:

* `default_import_route_filter: permit`
* `import_route_filters`
   * 1 - `permit 10.10.0.0/19`
   * 2 - `deny 10.10.0.0/16 ge 18 le 30`
   * 3 - `deny 120.120.154.0/24`
* `default_export_route_filter: deny`
* `export_route_filters`
   * `permit 10.10.0.0/18`

### How does a direct link match imported routes?
{: #importing-routes-example}

A direct link passes routes from your on-premises network through the `import_route_filters` to determine whether the direct link learns them. The following listing shows how each import route filter is evaluated:

```sh
Route filter 1
Action: permit
Address: 10.10.0.0
Mask length: 19
Minimum matching length (ge): 19
Maximum matching length (le): 19

Route filter 2
Action: deny
Address 10.10.0.0
Mask length: 16
Minimum matching length (ge): 18
Maximum matching length (le): 30

Route filter 3
Action: deny
Address 120.120.154.0
Mask length: 24
Minimum matching length (ge): 24
Maximum matching length (le): 24
```
{: screen}

Consider an on-premises network that is connected to a direct link with the following routes:

* Route 1 - `10.10.0.0/16`
* Route 2 - `10.10.0.0/18`
* Route 3 - `10.10.0.0/19`
* Route 4 - `120.120.154.0/24`
* Route 5 - `10.10.128.0/18`

The direct link learns only Route 1 (`10.10.0.0/16`) and Route 3 (`10.10.0.0/19`) and advertises them to the attached virtual connections.

* Route 1 - `10.10.0.0/16` does not match any import filter.
    * The route matches filter 2 by address and mask length, but the `ge` option of filter 2 changes the prefix match specification to start at `/18`, which excludes the `/16` mask of route 1.
    * The default import filter applies to this route. The default action is `permit`, so the direct link learns route 1.
* Route 2 - `10.10.0.0/18` matches only import filter 2.
    * The `ge` and `le` options of filter 2 extend the prefix match specification to include masks from `/18` to `/30`, which includes route 2.
    * The action of filter 2 is `deny`, so the direct link does not learn route 2.
* Route 3 - `10.10.0.0/19` matches import filters 1 and 2.
    * The route matches filter 1 by address and mask length. Filter 1 has no `ge` or `le` values, so only the exact mask length of `/19` matches.
    * The `ge` and `le` options of filter 2 also include route 3, because its `/19` mask falls between `/18` and `/30`.
    * Filter 1 comes before filter 2 in the list, so filter 1 has higher precedence. The action of filter 1 is `permit`, so the direct link learns route 3.
* Route 4 - `120.120.154.0/24` matches filter 3 exactly.
    * The action of filter 3 is `deny`, so the direct link does not learn route 4.
* Route 5 - `10.10.128.0/18` matches only import filter 2.
    * Route 5 is a `/18` subnet within `10.10.0.0/16`, so it falls within the `ge 18 le 30` range of filter 2.
    * The action of filter 2 is `deny`, so the direct link does not learn route 5.

### How does a direct link match exported routes?
{: #exporting-routes-example}

A direct link passes routes that it learns from any virtual connection through the `export_route_filters` to determine whether the direct link advertises them to your on-premises network. The following listing shows how the export route filter is evaluated:

```sh
Route filter 1
Action: permit
Address 10.10.0.0
Mask length: 18
Minimum matching length (ge): 18
Maximum matching length (le): 18
```
{: screen}

Consider a direct link with virtual connections that provide the following routes:

* Route 1 - `10.10.0.0/18`
* Route 2 - `10.10.0.0/19`

The direct link advertises only Route 1 (`10.10.0.0/18`) to your on-premises network.

* Route 1 - `10.10.0.0/18` matches export filter 1.
    * The action of filter 1 is `permit`, so the direct link advertises route 1.
* Route 2 - `10.10.0.0/19` does not match any export filter.
    * The default export filter applies to this route. The default action is `deny`, so the direct link does not advertise route 2.
    * Because no other route matches a filter in the export list, the direct link advertises no routes other than route 1.

## How do GE and LE matching lengths work in route filters?
{: #examples-matching-examples}

Instead of configuring multiple route filters for consecutive subnets, you can configure one filter with a summary route and minimum (GE) and maximum (LE) matching lengths that match the consecutive subnets. The following examples show which subnets a single route filter matches for each combination of GE and LE values.

### What does a route filter match when no GE or LE value is set?
{: #no-min-max-matching-length}

A route filter with prefix `192.168.64.0/18` and no GE or LE value matches only the single subnet `192.168.64.0/18`.

### What does a route filter match when GE and LE are equal?
{: #equal-min-max-matching-length}

A route filter with prefix `192.168.0.0/16`, GE `18`, and LE `18` matches the following subnets:

* `192.168.0.0/18`
* `192.168.64.0/18`
* `192.168.128.0/18`
* `192.168.192.0/18`

### What does a route filter match when GE and LE are different?
{: #unequal-min-max-matching-length}

A route filter with prefix `192.168.0.0/16`, GE `18`, and LE `19` matches the following subnets:

* `192.168.0.0/18`
* `192.168.64.0/18`
* `192.168.128.0/18`
* `192.168.192.0/18`
* `192.168.0.0/19`
* `192.168.32.0/19`
* `192.168.64.0/19`
* `192.168.96.0/19`
* `192.168.128.0/19`
* `192.168.160.0/19`
* `192.168.192.0/19`
* `192.168.224.0/19`

### What does a route filter match when only GE is set?
{: #only-min-matching-length}

A route filter with prefix `192.168.0.0/30` and GE `30` matches the following subnets. When you specify only GE, the maximum matching length is `32`.

* `192.168.0.0/30`
* `192.168.0.0/31`
* `192.168.0.2/31`
* `192.168.0.0/32`
* `192.168.0.1/32`
* `192.168.0.2/32`
* `192.168.0.3/32`

### What does a route filter match when only LE is set?
{: #only-max-matching-length}

A route filter with prefix `192.168.0.0/16` and LE `19` matches the following subnets. When you specify only LE, the minimum matching length is the mask length of the prefix, which is `16` in this example.

* `192.168.0.0/16`
* `192.168.0.0/17`
* `192.168.128.0/17`
* `192.168.0.0/18`
* `192.168.64.0/18`
* `192.168.128.0/18`
* `192.168.192.0/18`
* `192.168.0.0/19`
* `192.168.32.0/19`
* `192.168.64.0/19`
* `192.168.96.0/19`
* `192.168.128.0/19`
* `192.168.160.0/19`
* `192.168.192.0/19`
* `192.168.224.0/19`
