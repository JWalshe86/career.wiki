# Google Maps Api

going to try [django google maps tutorial](https://youtu.be/5DBFS1FHkRg?si=kjHQUHs3qJQ4S-BY)

* [Google cloud setup](https://cloud.google.com/)

Created JobSearchMap project
![image](https://github.com/user-attachments/assets/3c672cbf-770f-4d7e-9954-16e057e79ec1)

Installed 'python-dotenv' and google api key kept secret using .env file

* Installed `pip install googlemaps`

[NickMol/Django-Google-Maps-Api Github](https://github.com/NickMol/Django-Google-Maps-API-Tutorial)

Map home template renders with this urls.py
```
from django.urls import path
from .views import *

urlpatterns = [
    path("", HomeView.as_view(), name='my_home_view'), 
    path("geocoding/<int:pk>", GeocodingView.as_view(), name='my_geocoding_view'), 
    path("distance", DistanceView.as_view(), name='my_distance_view'), 
    path("map", MapView.as_view(), name='my_map_view'), 
   
   

]
```


![image](https://github.com/user-attachments/assets/1db45902-4d8e-408a-a991-d52e8f1d5019)

Geocoding link data displays & css renders
![image](https://github.com/user-attachments/assets/4321b09d-e682-4cf4-b642-0e2bb3c8f0b1)


