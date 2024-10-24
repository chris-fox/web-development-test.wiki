## **Testing the latest functionality**
How to test production applications in the DEV and QA environments? 

### **Web AppBuilder** <br>
Using these links, replace the `item-id` with the id of your published Web AppBuilder app (runtime) item.
The production app you want to load in devext or qaext must be shared publicly for this to work. It is not necessary for the web map to be shared publicly.
- dev: https://devext.arcgis.com/apps/webappviewer/index.html?config=https://www.arcgis.com/sharing/rest/content/items/item-id/data?f=json
- qa: https://qaext.arcgis.com/apps/webappviewer/index.html?config=https://www.arcgis.com/sharing/rest/content/items/item-id/data?f=json


### **Experience Builder** <br>
Ask someone from the Solutions Web Development team for help setting up testing of your app in dev or qa.


### **ArcGIS Dashboards** <br>
You can open existing production dashboards in devext or qaext mode by using the following steps

Example:
- dev: https://solutions.mapsdevext.arcgis.com/apps/dashboards/new#id=d0966596a1db48b5afa0b383938e1deb&p=www
- qa:  https://solutions.mapsqaext.arcgis.com/apps/dashboards/new#id=d0966596a1db48b5afa0b383938e1deb&p=www

In each example, the first part of url is referencing the dev or qa org. You will replace the item id with the item id of the dashboard that is currently in production.  The rest of the url parameters stays the exact same.  You will be prompted to provide you production credentials when you load the url, and then will be guided through making a copy in qaext or devext.

### **ArcGIS Instant Apps** <br>
You can open existing production Instant Apps in devext or qaext mode by using the following steps

Example:
- dev: https://devext.arcgis.com/apps/instant/sidebar/index.html?env=arcgissolutions.maps&appid=f78a7dc06349422bb8806c842dd1e3dd
- qa: https://qaext.arcgis.com/apps/instant/sidebar/index.html?env=arcgissolutions.maps&appid=f78a7dc06349422bb8806c842dd1e3dd

In the URL, update the organization domain name and the app item id.
`https://qaext.arcgis.com/apps/instant/sidebar/index.html?env=[org].maps&appid=[item-id]`