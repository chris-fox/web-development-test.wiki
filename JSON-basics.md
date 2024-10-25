JSON (JavaScript Object Notation) is a lightweight data interchange format that is easy for humans to read and write and easy for machines to parse and generate. It is often used for transmitting data in web applications between a server and a client. Items in ArcGIS Online and ArcGIS Enterprise are primary stored as JSON and as a result the majority of the files in this repo are JSON. Understanding JSON will help you better understand how the items of a solution are defined and how they can be modified.

## Key features of JSON

1. **Lightweight**: JSON is a simple text format that is easy to read and write.
2. **Language Independent**: Although it is based on JavaScript, JSON is supported by many programming languages, including Python, Java, C#, and more.
3. **Structured Data**: JSON allows you to represent complex data structures, including objects and arrays.

## JSON syntax

### Basic structure

- **Objects**: An unordered collection of key/value pairs enclosed in curly braces `{}`.
- **Arrays**: An ordered list of values enclosed in square brackets `[]`.

### Example

```json
{
  "name": "John Doe",
  "age": 30,
  "isStudent": false,
  "courses": ["Math", "Science", "History"],
  "address": {
    "street": "123 Main St",
    "city": "Anytown",
    "zip": "12345"
  }
}
```
### Explanation of the example
* **Key/Value Pairs**: Each key is a string followed by a colon and then the value. For example, "name": "John Doe".
* **Data Types**: JSON supports several data types:
  * **String**: Text enclosed in double quotes.
  * **Number**: Numeric values (integer or floating-point).
  * **Boolean**: true or false.
  * **Array**: A list of values (e.g., ["Math", "Science"]).
  * **Object**: A nested JSON object (e.g., "address": { ... }).

## JSON in ArcGIS Online and Enterprise

Items in ArcGIS Online and ArcGIS Enterprise are primary stored as JSON. Each item has an item.json file which stores properties about the item including the item id, type, title, description and tags. When you make changes on the item details page it writes this information to the item.json. 

### Example JSON representation of an item
Below is an abbreviated example of the item.json of the [Topographic Web Map](https://www.arcgis.com/home/item.html?id=67372ff42cd145319639a99152b15bc3) from the Living Atlas in ArcGIS Online. You can also view [item.json](https://www.arcgis.com/sharing/rest/content/items/67372ff42cd145319639a99152b15bc3/item?f=pjson) for an item in the browser. You can replace the item id in the url for any public item in ArcGIS Online to view the item.json.

```json
{
  "id": "67372ff42cd145319639a99152b15bc3",
  "title": "Topographic",
  "type": "Web Map",
  "owner": "esri",
  "tags": ["basemap", "esri_basemap", "vector", "topographic", "hillshade", "relief", "esri_vector"],
  "thumbnail": "thumbnail/Topographic_600x400_thumb.jpg",
  "extent": [
    [
      -158.6953,
      1.2855
    ],
    [
      71.9296,
      77.2084
    ]
  ],
  "access": "public",
  "snippet": "This web map provides a detailed vector basemap for the world featuring a classic Esri topographic map style including a relief map.",
  "description": "This web map provides a detailed vector basemap for the world symbolized with a classic Esri topographic map style including a shaded relief layer for added context.  The web map is very similar in content and style to the popular <a href='https://goto.arcgisonline.com/maps/World_Topo_Map' rel='nofollow ugc' target='_blank'>World Topographic Map<\/a>, which is delivered as a tile layer with raster fused map cache."
}
```

### Explanation of the example

1. **id**: A unique identifier for the item.
2. **title**: The title or name of the item.
3. **type**: The type of item (e.g., Web Map, Feature Service).
5. **owner**: The username of the item owner.
8. **tags**: Keywords or tags associated with the item.
9. **thumbnail**: The URL to the thumbnail image of the item.
10. **extent**: The geographic extent or bounding box of the item.
12. **access**: The access level of the item (public, private, shared).
13. **snippet**: Brief summary or teaser text of the item.
14. **description**: More detailed and comprehensive explanation of the item.

Items may also include a data.json file. An Item's data.json stores the properties, settings or configurations of the item. For example in a Web Map the data.json stores the definition of the layers in the web map including things like the symbology, pop-ups, labels, etc. When you make changes to the web map via the MapViewer the settings are stored in the data.json. 

Other common item types that have data.json file for storing their configurations include Dashboards, Web Experiences, Instant Apps, Hub Sites, and Hosted Feature Layers.

You can view the [data.json](https://www.arcgis.com/sharing/rest/content/items/67372ff42cd145319639a99152b15bc3/data?f=pjson) for an item in the browser.  You can replace the item id in the url for any public item in ArcGIS Online to view the data.json.

## ArcGIS Assistant
[ArcGIS Assistant](https://assistant.esri-ps.com/) is a web application that allows you to view and modify the underlying JSON for any item in ArcGIS Online or Enterprise. It is a helpful tool that you can use to better understand how settings in your items are persisted and update settings that can't or are not easily updated using the supported app. For example, it is not possible to swap out the service using by a layer in a web map through the Map Viewer, but you can do this using ArcGIS Assistant.

While it can a very helpful tool ArcGIS Assistant allows users to make potentially destructive modifications to their content. If you are just starting out with JSON or not familiar with a given item type it would be best to create a copy of your item before making any changes. If the change doesn't work or breaks the item you can just delete it and go back to the original.