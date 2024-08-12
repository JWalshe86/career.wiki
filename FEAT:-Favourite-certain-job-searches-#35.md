# Favourite Job Searches

[Insert a checkbox in django form](https://stackoverflow.com/questions/6195424/how-to-insert-a-checkbox-in-a-django-form)

Added BooleanField to Jobsearch class in jobs/models.py
```
favourite = models.BooleanField(default=False)   
```
![image](https://github.com/user-attachments/assets/bfc94d21-6f05-4464-96bb-f74e6a9136ca)

## Render favourites on different template

Put this in favs template
```
{% extends 'base.html' %}

{% block content %}

{{ favs }}
{% endblock %}
```

Created this url
```
 path("favs/", views.favs_display, name="favs_display"),
 
```

Created this def in jobs/views.py returns objects where favourite value is True. (https://www.w3schools.com/django/django_queryset_filter.php)
```
def favs_display(request):
    
    favs = Jobsearch.objects.filter(favourite = True).values()

    context = {
        "favs": favs,
    }
        
    return render(request, "jobs/favourites.html", context)

```
object where value for favourite is True renders 

🎉 
![image](https://github.com/user-attachments/assets/c6e10332-b4c7-4036-aa0e-9fe35bb70519)






