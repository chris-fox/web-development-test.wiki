# User Query
{query_string}

# Context

## Solution
This ArcGIS Solution can be used to to perform routine asset inspections and monitor asset inspection progress. To support this solution you will need to define a schema with two tables: the asset and its related inspections. Each asset can have many related inspection records. The asset table should include fields to capture details about the asset. The inspections table should include fields to capture information about the current state or condition of the asset, when it was inspected, and any other notes.

```json
{
    "name": "Asset Inspections",
    "description": "Asset Inspections can be used to perform routine asset inspections and monitor asset inspection progress."
}
```

## Items
```json
[
    {
        "title": "Asset Inspection Dashboard",
        "description": "An ArcGIS Dashboards app used to monitor asset inspections.",
        "id": "b21885d38b3c4924922ce36c90112737",
        "type": "Dashboard"
    },
    {
        "title": "Asset Inspection Dashboard",
        "description": "A map used by the Asset Inspection Dashboard app to monitor asset inspections.",
        "id": "68b2b88fb7544614ab8e37b0b8a5d759",
        "type": "Web Map"
    },
    {
        "title": "Asset Inspection Field Map",
        "description": "A map used in ArcGIS Field Maps to inspect Assets in the field.",
        "id": "18e381777a28475bb290a7cc86c1e714",
        "type": "Web Map"
    },
    {
        "title": "Assets_dashboard",
        "description": "A hosted feature layer view used to monitor asset inspections.",
        "id": "649bb0cfce7b4172a54960d702516342",
        "type": "Feature Service"
    },
    {
        "title": "Assets_field",
        "description": "A hosted feature layer view used to inspect assets.",
        "id": "0bd4ecf9c95e4dcd8ff1744adc12f323",
        "type": "Feature Service"
    },
    {
        "title": "Assets",
        "description": "A hosted feature layer used to store asset and inspection details.",
        "id": "36d0bdce3a74436f8314c88c9667003e",
        "type": "Feature Service"
    }
]
```

## Layers
```json
[
    {
        "name": "Assets",
        "id": 0,
        "fields": []
    },
    {
        "name": "Inspections",
        "id": 1,
        "fields": []
    }
]
```
