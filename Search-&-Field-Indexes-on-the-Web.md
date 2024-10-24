# Overview

Search tools on the web provide a way to perform search operations on locator services, map and feature services, table layers, and more. Field Indexes can be created to return more specific search suggestions and results and to optimize the performance of these operations. Learn how to configure field indexes for layer-based feature searches in your Solutions.

___

You’ll find the [Search widget](https://developers.arcgis.com/javascript/latest/api-reference/esri-widgets-Search.html) to be the default out-of-the-box searching tool in Map Viewer, Experience Builder, Instant Apps, Dashboards, and some other products across the platform.

If using a locator with a geocoding service (such as Esri's ArcGIS World Geocoding Service for finding addresses and places), the [findAddressCandidates](https://developers.arcgis.com/rest/geocode/api-reference/geocoding-find-address-candidates.htm) operation is used, whereas **queries are used on feature layers**. Feature layer queries can be problematic, as they can affect server performance. Heavy queries from searches have been known to cause performance issues in ArcGIS Online due to viral maps and apps.

The Search widget uses different methods to retrieve **search suggestions** and **search results**.

* **Search suggestions** can be problematic because queries are sent _as you type_.
* **Search results** are less problematic because the query is only sent once you hit search/enter, or choose one of the suggestions.

To fully leverage the power of searching for features in Maps and Apps, you will want to configure Full-text field indexes for your feature layers.


# Full-text field index

Field indexes, also known as attribute indexes, are used to locate features that match an attribute query.
An additional type of field index is a _full-text_ field index. A full-text index works on fields that contain strings with multiple words or terms. The index tokenizes the string into smaller units such as individual words or terms to improve the overall search performance.

## How it works

Indexes are usually created when you author a layer search under the application settings of a web map or within an app. See [Create field indexes](https://devtopia.esri.com/WebGIS/solution-items/wiki/Search-&-Field-Indexes-on-the-Web#create-field-indexes).
System field indexes (e.g. ObjectID and Editor tracking fields) will always be present by default and cannot be removed.

To quickly view field indexes for a feature layer, go to the layer item **Settings**. In the **Feature layer** section, under **Manage indexes**, click **Field indexes**.

<img src="https://devtopia.esri.com/storage/user/3259/files/f080bc49-3890-4377-b5e5-dc25e629ccaf" width="600">

<details>
<summary><strong><u>Without</u> any index</strong></summary>

In this case, a Layer search is configured in the web map settings, but from the feature layer standpoint, no attribute or full-text index is defined. This case could occur if the indexes were somehow deleted after the fact. The search suggestions you will get in this case will resemble what you would get when an attribute index is defined, but **performance will be affected** for larger datasets with many values to search.

<img src="https://devtopia.esri.com/storage/user/3259/files/f8c5872a-e798-4095-8ce7-b8384ae05e0e" width="700">
<img src="https://devtopia.esri.com/storage/user/3259/files/1482d8e7-3188-44ec-8f92-de3da13cfc76" width="700">

Examples of field search suggestions: returns records where the prefix of the first word matches the search term.
* Record A has a field with the string value of "xyz<u>abc</u>". If you search "abc", Record A is NOT returned.
* Record B has a field with the string value of "xyz <u>abc</u>". If you search "abc", Record B is NOT returned.
* Record C has a field with the string value of "<u>abc</u>xyz". If you search "abc", **Record C is returned**.

<img src="https://devtopia.esri.com/storage/user/3259/files/5ca2a02d-1aa2-467b-aeca-9fd23c63a39b" width="600">

_Sample web map: [Field Search without indexes](https://www.arcgis.com/home/item.html?id=a286841e78474bf8bd6c82daa10da984)_

</details>

<details>
<summary><strong><u>Without</u> full-text index</strong></summary>

From the feature layer standpoint: an attribute index is defined, but no full-text index is defined.

<img src="https://devtopia.esri.com/storage/user/3259/files/ac43e1f2-5643-4031-9395-7309f2f679e6" width="700">

Examples of field search suggestions: returns records where the prefix of the first word matches the search term.
* Record A has a field with the string value of "xyz<u>abc</u>". If you search "abc", Record A is NOT returned.
* Record B has a field with the string value of "xyz <u>abc</u>". If you search "abc", Record B is NOT returned.
* Record C has a field with the string value of "<u>abc</u>xyz". If you search "abc", **Record C is returned**.

<img src="https://devtopia.esri.com/storage/user/3259/files/1c06bd4b-0a2a-4e9f-a1a0-2d9ef89a0328" width="600">

_Sample web map: [Field Search without full-text index](https://www.arcgis.com/home/item.html?id=dc53a071b10b48059a77f66a636c9ae5)_

</details>


<details>
<summary><strong><u>With</u> full-text index</strong></summary>

From the feature layer standpoint: both an attribute index and a full-text index are defined.

<img src="https://devtopia.esri.com/storage/user/3259/files/7e3479c5-280a-41e3-9834-bb3574cefc59" width="700">

Examples of field search suggestions: returns records where the prefix of any word within a string of words matches the search term.
* Record A has a field with the string value of "xyz<u>abc</u>". If you search "abc", Record A is NOT returned.
* Record B has a field with the string value of "xyz <u>abc</u>". If you search "abc", **Record B is returned**.
* Record C has a field with the string value of "<u>abc</u>xyz". If you search "abc", **Record C is returned**.

<img src="https://devtopia.esri.com/storage/user/3259/files/aac978bd-1ee8-49c2-84e7-9beecebc142a" width="600">


_Sample web map: [Field Search with full-text index](https://www.arcgis.com/home/item.html?id=215f7e895cf14b2e96be5c31bb19b796)_

__

</details>

> **Wildcard**: You'll notice from the examples above that none of the options support a wildcard CONTAINS %abc% where `Record A: xyzabc` would be returned as a suggestion. To make the search faster and more efficient with a layer-based source, leading wildcard in layer-based source searches is no longer supported [since November 2022](https://developers.arcgis.com/javascript/latest/4.25/#search-performance-improvements) for generating search suggestions.
>
> <img src="https://devtopia.esri.com/storage/user/3259/files/c3ea4e31-5672-498b-884a-8f8161a82a42" width="150">

> **ArcGIS Enterprise**: Full-text field indexes are not yet supported in ArcGIS Enterprise Hosted feature service.

> **Best practice**: For optimal performance, only add indexes to fields that you know will be queried. It is not recommended that you add indexes to fields that are frequently edited as it can take longer to update an indexed field.


## Create field indexes

The configuration options detailed below will automatically generate attribute and full-text indexes for fields to support search.

<details>
<summary><strong>From the Web Map Settings</strong></summary>

By default, searching in a web map with/without layers added, will use the org’s configured locators to find an address or a place.

<img src="https://devtopia.esri.com/storage/user/3259/files/493943fe-50a0-41f3-a39e-bfbf14366ec2" width="600">

From the map item settings, configure field searches by layer:

<img src="https://devtopia.esri.com/storage/user/3259/files/ec0b0b81-80f5-46b9-9849-4632d7f0072b" width="600">

Once you Save these new Search By Layer Application Settings, new field indexes will be added for the search fields in the feature layer. You can view these changes from the Feature layer item Settings, under Manage indexes and Field indexes:

<img src="https://devtopia.esri.com/storage/user/3259/files/43ef0c26-8cfd-4365-9bc2-0400fc98bc19" width="600">


</details>

<details>
<summary><strong>In Instant Apps</strong></summary>

The Instant Apps search widget will not support the Layer searches configured in the web map item settings. You need to manually configure new layer searches again from within the Search configuration. If field indexes do not exist yet, they will be added to the feature layer.

E.g. Map has a Layer search configured in the item settings:

<img src="https://devtopia.esri.com/storage/user/3259/files/ec0b0b81-80f5-46b9-9849-4632d7f0072b" width="600">

When the Instant Apps configuration loads, the Layer search is not transferred.

<img src="https://devtopia.esri.com/storage/user/3259/files/d92af2c2-d698-4f26-ae90-ad0221e89d1b" width="250">

This needs to be configured again (+ Add a source) in the search settings. Make sure to click Done to apply the search changes.

<img src="https://devtopia.esri.com/storage/user/3259/files/d5e49426-6fb6-4151-abec-432a79d54a70" width="250">

Also, field indexes will only be added to the Feature layer once you <u>Publish</u> the application. These may take a moment to be generated.


</details>

<details>
<summary><strong>In Experience Builder</strong></summary>

To leverage the Layer searches configured in the web map item settings, you can use the Search tool in the Map widget.
Other widgets, such as the standalone [Search widget](https://doc.arcgis.com/en/experience-builder/latest/configure-widgets/search-widget.htm) and the search from within the [List](https://doc.arcgis.com/en/experience-builder/latest/configure-widgets/list-widget.htm) and [Table](https://doc.arcgis.com/en/experience-builder/latest/configure-widgets/table-widget.htm) widgets, will not support the Layer searches configured in the web map item settings. You need to manually configure new layer searches again from within the widget configurations. If field indexes do not exist yet, they will be added to the feature layer.

<img src="https://devtopia.esri.com/storage/user/3259/files/8a70ed81-5288-49df-b76e-8b5221f30c31" width="300">
<img src="https://devtopia.esri.com/storage/user/3259/files/48dc1d26-6ef6-4262-81ff-a19858bb7d1a" width="200">

Field indexes will only be added to the Feature layer once you <u>Save</u> the application. These may take a moment to be generated.

__

</details>

If indexes for a Feature layer were not added or are not aligned with the search fields after configuring searches using the steps above, you can modify these manually by removing and [adding indexes](https://doc.arcgis.com/en/arcgis-online/manage-data/manage-hosted-feature-layers.htm#ESRI_SECTION1_0D8D9E34EAB642228377FAAE466A826C) from the feature layer item settings.

<img src="https://devtopia.esri.com/storage/user/3259/files/d72b43bf-ce42-4e5b-9b29-a94a76190f7f" width="600">


</details>

<details>
<summary><h2><strong>Solution items</strong></h2></summary>

To quickly review your indexes for a given feature service and make sure these will be deployed as expected with your solution, verify the Index property in your Feature Service `properties.json` file.

<img src="https://devtopia.esri.com/storage/user/3259/files/5ad7fb75-3634-4a25-8194-107eb86c63e0" width="600">


</details>


# Search options (exact match)

Across the different search configurations, you'll see options for searching "Exact match", "Equals", and "Contains", but basically:

* **Equals** is when `Exact Match = True`, example with full-text index:

<img src="https://devtopia.esri.com/storage/user/3259/files/041ded3b-96d9-40d1-abf0-7378a166a02b" width="500">

* **Contains** is when `Exact Match = False`, example with full-text index:

<img src="https://devtopia.esri.com/storage/user/3259/files/72b8ca55-d192-46a9-b087-f39ea3796143" width="500">

In the web map application settings, you can choose between `Equals` or `Contains` when setting up a Layer search.

<img src="https://devtopia.esri.com/storage/user/3259/files/28d770a9-3ab8-47c3-9fe2-68780b9f2c96" width="600">

In web applications, search widget configurations will usually provide a checkbox or toggle option for "Exact Match" to opt into this behavior.



___

> **Useful resources**
> * [Manage field and spatial indexes](https://developers.arcgis.com/documentation/mapping-apis-and-services/data-hosting/feature-services/field-and-spatial-indexes/)
> * [Add a full-text index to string attribute fields](https://doc.arcgis.com/en/arcgis-online/manage-data/manage-hosted-feature-layers.htm#ESRI_SECTION2_F6491A1D57D24DE6AB5EC2F659D9C77C)
> * [Searching for Features in Maps and Apps](https://www.esri.com/arcgis-blog/products/arcgis-online/mapping/searching-for-features-in-maps-and-apps/)
> * [Search widget (JS SDK)](https://developers.arcgis.com/javascript/latest/api-reference/esri-widgets-Search.html)
> * [Search widget (Experience Builder)](https://doc.arcgis.com/en/experience-builder/latest/configure-widgets/search-widget.htm)



