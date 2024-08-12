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
{{ jobsearch }}
{% endblock %}
```

Created this url
```
path("favs/<int:jobsearch_id>/", views.favs_display, name="favs_display"), 
```

Created this def in jobs/views.py
```
def favs_display(request, jobsearch_id):
    
    jobsearch = get_object_or_404(Jobsearch, pk=jobsearch_id)
    context = {
        "jobsearch": jobsearch,
    }
        
    return render(request, "jobs/favourites.html", context)

```

![image](https://github.com/user-attachments/assets/232f172b-cf13-4b1f-80f0-4ca8d0c02516)
