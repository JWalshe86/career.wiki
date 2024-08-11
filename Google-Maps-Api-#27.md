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

## Take data from job searches for geo maps

Updated jobs/models.py 
```
class Jobsearch(models.Model):
    

    name = models.CharField(max_length=127)
    zipcode = models.CharField(max_length=200,blank=True, null=True)
    city = models.CharField(max_length=127)
    country = models.CharField(max_length=200,blank=True, null=True)
    address = models.CharField(max_length=200,blank=True, null=True)
    tech = models.CharField(max_length=127, null=True, blank=True)
    url = models.CharField(max_length=100, null=True, blank=True)
    role = models.CharField(blank=True, default=None, max_length=127, null=True)
    text_used = models.TextField(null=True, blank=True)
    method = models.CharField(blank=True, choices=METHOD_CHOICES, default='lkeasy', max_length=127, null=True)
    response = models.CharField(blank=True, choices=RESPONSE_CHOICES, default='pending', max_length=127, null=True)
    search_imgs = models.ImageField(blank=True, upload_to='static/images/%Y/%m/%d')
    docfile = models.FileField(blank=True, upload_to='static/documents/%Y/%m/%d')
    created_at = models.DateField(auto_now_add=True)
    edited_at = models.DateTimeField(auto_now=True)

    lat = models.CharField(max_length=200,blank=True, null=True)
    lng = models.CharField(max_length=200,blank=True, null=True)
    place_id = models.CharField(max_length=200,blank=True, null=True)



    class Meta:
        ordering = ['-created_at']


    def __str__(self):
        return f'{self.organisation} {self.created_at}'
```
Changing model from Location to Jobsearch & Jobsearch tables display
![image](https://github.com/user-attachments/assets/3ee28b12-9e1b-483b-82f9-1e24fe244842)

🐛 
![image](https://github.com/user-attachments/assets/3b09c788-73f1-4c75-b78d-0db8d3e1154f)

Correct location of maps displaying when data entered:
![image](https://github.com/user-attachments/assets/e85a6315-5dd9-4ad8-865a-f4e2486eeee3)

## Move google maps to dashboard

Map renders from jobs app using the following jobs/urls.py
```
from django.urls import path

from . import views
from map.views import *

urlpatterns = [
          # path("jobsdashboard/", views.display_lkdata, name="display_lkdata"),
          path("map/", MapView.as_view(), name='my_map_view'),
          path("add_lkdata/", views.add_lkdata, name="add_lkdata"),
          path("jobs_searched/", views.jobs_searched, name="jobs_searched"),
          path("add_jobsearch/", views.add_jobsearch, name="add_jobsearch"),
          path("^<int:jobsearch_id>/$", views.jobsearch_detail, name="jobsearch_detail"),
          path("edit/<int:jobsearch_id>/", views.edit_jobsearch, name="edit_jobsearch"),
          path("delete/<int:jobsearch_id>/", views.delete_jobsearch, name="delete_jobsearch"),
        ]
```

Think I need a [global context variable](https://medium.com/@malvin.lok/how-to-add-global-variable-on-django-template-83e57a96a8b5)

Global context processors working
![image](https://github.com/user-attachments/assets/cf2363c1-fdd6-4078-9929-f9e2fdaaa7bc)
This was in settings.py
![image](https://github.com/user-attachments/assets/f1fb8e09-853f-457e-969f-1843868a2df5)
This was in jobs/views.py
```
def global_variables(request):
    settings = Lkdata.objects.all() 
    return {'GLOBAL_XXX': settings}
```


template renders in both jobs & map templates

Rendering lkdata from map view
![image](https://github.com/user-attachments/assets/f00a79ac-feec-44eb-a636-0e5908570b50)

🎉 🎉 🥇 
data from lkdata & maps render on same template using single view
![image](https://github.com/user-attachments/assets/9d54c884-fa1f-4586-a1d9-158b55195bcc)


[google-maps-working-locally-but-not-on-heroku](https://stackoverflow.com/questions/47965914/google-maps-working-locally-but-not-on-heroku)
```
uncaught (in promise) TypeError: Cannot read properties of undefined (reading 'lat')
```
This error only arrises on heroku

![image](https://github.com/user-attachments/assets/a1ec98c3-3964-4bda-9e47-9729926ec420)
![image](https://github.com/user-attachments/assets/cfde39bf-6dfe-496b-a6af-89f223e82abb)
There's no map data in the postgres db, I updated it using a data command for the local mysql 

