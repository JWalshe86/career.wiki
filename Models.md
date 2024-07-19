Will try this to [use excel data in django model](https://www.meanpug.com/sync-data-to-and-from-google-sheets-with-django-gsheets/)

Recommended to use [ngrok](https://ngrok.com/) to use https

🎉 Site displays on https:// using ngrok
![image](https://github.com/user-attachments/assets/b880fce9-105d-44bf-8684-70f21be910e1)

![image](https://github.com/user-attachments/assets/e37e99ac-58c8-4be9-8f35-b9d32282f93d)

Inserted this to settings.py
![image](https://github.com/user-attachments/assets/d5bd6601-be94-41fd-ad95-cc9dd1aa0424)

![image](https://github.com/user-attachments/assets/056c1076-13c6-4b25-8a6a-5d96faede6e2)

![image](https://github.com/user-attachments/assets/cc545144-731d-47b1-a67f-39472319b8f3)

Installing [allauth](https://docs.allauth.org/en/latest/installation/quickstart.html)

Not sure what to put in here
![image](https://github.com/user-attachments/assets/0cdcb586-c0eb-43bb-9dda-fb93913975c5)

![image](https://github.com/user-attachments/assets/5425b765-8bc8-406b-a908-8959f692b8d6)

## job search model

```
from django.db import models

class Jobsearch(models.Model):

    first_name = models.CharField(max_length=127)
    last_name = models.CharField(max_length=127)
    email = models.CharField(max_length=127, null=True, blank=True, default=None)
    phone = models.CharField(max_length=127, null=True, blank=True, default=None)

    def __str__(self):
        return f'{self.first_name} {self.last_name}'
```

![image](https://github.com/user-attachments/assets/843aad54-140a-4af0-a5b7-cbd363739ec7)


Job search model update
```
from django.db import models

class Jobsearch(models.Model):

    organistion = models.CharField(max_length=127)
    url = models.URLField(max_length=300)
    contact = models.CharField(max_length=127, null=True, blank=True, default=None)
    role = models.CharField(max_length=127, null=True, blank=True, default=None)
    text_used = models.TextField()
    method = models.CharField(max_length=127, null=True, blank=True, default=None)
    response = models.CharField(max_length=127, null=True, blank=True, default=None)
    search_imgs = models.ImageField(upload_to=None, height_field=None, width_field=None, max_length=100)

    def __str__(self):
        return f'{self.first_name} {self.last_name}'

```

Tailored job search form now sending data to mysql db
🎉 
![image](https://github.com/user-attachments/assets/08709593-27fd-49d1-b63b-2d72df5d7dae)

Added crispy forms & images are no longer always required
![image](https://github.com/user-attachments/assets/1b1e6acd-76b0-44e8-99ac-cabc0da7f8c6)

🎉 
PDF files going into documents folder by date [how add files to django model](https://stackoverflow.com/questions/5871730/how-to-upload-a-file-in-django)
![image](https://github.com/user-attachments/assets/87b8527c-6b79-429b-af01-5f26eba7858d)

Created date/time on job search entries now
![image](https://github.com/user-attachments/assets/6300b8fb-9be5-4489-9dbb-cb99952f6831)


[Django dropdown model](https://stackoverflow.com/questions/31130706/dropdown-in-django-model)
Added dropdown for method of search
![image](https://github.com/user-attachments/assets/666ca8c9-bb66-48a6-83da-71e61c3c1a9d)
Blank is also allowed for the url input now. 
Use this for the model
```
from django.db import models
    

METHOD_CHOICES = (
    ('lkpsearch', 'LKPSearch'),
    ('cislack', 'CISLACK'),
    ('lkjobsug', 'LKJOBSUG'),
    ('inform', 'INFORM'),
            )


class Jobsearch(models.Model):
    

    organisation = models.CharField(max_length=127)
    url = models.URLField(max_length=300, null=True, blank=True)
    contact = models.CharField(max_length=127, null=True, blank=True, default=None)
    role = models.CharField(blank=True, default=None, max_length=127, null=True)
    text_used = models.TextField()
    method = models.CharField(blank=True, choices=METHOD_CHOICES, default='lkpsearch', max_length=127, null=True)
    response = models.CharField(max_length=127, null=True, blank=True, default=None)
    search_imgs = models.ImageField(blank=True, upload_to=None)
    docfile = models.FileField(blank=True, upload_to='documents/%Y/%m/%d')
    created_at = models.DateTimeField(auto_now_add=True)


    def __str__(self):
        return f'{self.organisation} {self.created_at}'
```



