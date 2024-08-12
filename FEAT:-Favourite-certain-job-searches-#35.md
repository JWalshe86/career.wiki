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

{% for fav in favs %}
<div class="container">
<div class="row">
<div class="col">
{{ fav.name }}
</div>
<div class="col">
{{ fav.status }}
</div>
</div>
</div>
{% endfor %}


{% endblock %}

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
![image](https://github.com/user-attachments/assets/bec36287-84f2-4e19-ba21-fa0c35809287)





