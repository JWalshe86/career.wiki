Create css for job_searches.html

Google sheet input appears with bootstrap enabled using {% extends base.html %}
![image](https://github.com/user-attachments/assets/e9da37ad-3475-441c-8702-5f817b16e7b2)

Going to push to google sheets from this form instead of importing
![image](https://github.com/user-attachments/assets/b3eb71aa-9f13-4365-b958-1b71bd6e3b5c)

## link to mysql

Using [Learn how to master building and interacting with databases within a Django project](https://www.udemy.com/course/django-4x-orm-mastery/learn/lecture/42084908#overview)

Going to try [vim-dadbod](https://github.com/tpope/vim-dadbod)

[vim dad-bod youtube review](https://youtu.be/ALGBuFLzDSA?si=2YtKcD_XJPHUgWYW)

DB command working
![image](https://github.com/user-attachments/assets/ab490e47-9a41-49fc-9df2-4323f63aa5b9)

DBUI Working & Autocomplete
![image](https://github.com/user-attachments/assets/66203493-bd16-43e5-936a-3b6289098525)

Using [vim-dadbod-ui readme](https://github.com/kristijanhusak/vim-dadbod-ui?tab=readme-ov-file#through-environment-variables)
Put these into .env 
![image](https://github.com/user-attachments/assets/042eddc6-f10f-4b32-be0a-63fa0d618086)
Put these into .vimrc
![image](https://github.com/user-attachments/assets/20dd4ab6-c4c4-4625-ba9b-c1f054cc9bad)

[youtube how connect django to mysql](https://youtu.be/5g_xIwxLSJk?si=hWtP8qoIBqKaIglB)

### [Installing mysql workbench](https://dev.mysql.com/doc/workbench/en/wb-installing-linux.html)
To run use: 
```
mysql-workbench-community
```


![image](https://github.com/user-attachments/assets/ea992186-1df1-4c0c-becf-e760948b1fd7)

![image](https://github.com/user-attachments/assets/a1cfd2a8-4c83-4437-b2a0-a6d03d6fbb52)
![image](https://github.com/user-attachments/assets/864b0058-1b38-4e7a-8d80-9f56719f8e22)

Installed mysqlclient
![image](https://github.com/user-attachments/assets/3003da5e-8b7c-48d3-b213-ba2b306e9482)

🐛 I think it's connecting to the wrong mysqld.sock

![image](https://github.com/user-attachments/assets/80d48bc2-c641-43ba-ba91-edfd6621d12c)
Should be in
```
z /opt/lampp/lib/mysql/
```
:bug: have you installed mysqlclient?

This appeared to fix it
```
import pymysql

pymysql.install_as_MySQLdb()
```

![image](https://github.com/user-attachments/assets/cb83d613-e1e4-4b01-a78d-d43bcde6f0ea)

I think this is my issue:
![image](https://github.com/user-attachments/assets/9459cc42-92f1-4f10-8b93-51addeaebaa6)

mysql is running:
![image](https://github.com/user-attachments/assets/d38a00d9-703a-43bf-8b56-2f96f41fdeca)

:bug:
![image](https://github.com/user-attachments/assets/56330871-c563-4e79-b8f9-d77dddc6fd36)

🎉 Connecting to mysql from django career project
![image](https://github.com/user-attachments/assets/b241e20e-47ab-441b-a451-b71c8a30e7bb)

###
Locally installing phpmyadmin
```
sudo apt install phpmyadmin php-mbstring php-zip php-gd php-json php-curl
```

![image](https://github.com/user-attachments/assets/fc0db89c-fa0f-4440-839c-c1c4f7b097ff)

For access denied for root@localhost error:
![image](https://github.com/user-attachments/assets/8b97d755-0770-4dfb-9076-4efac42fa4da)

![image](https://github.com/user-attachments/assets/0052f46d-c177-4b2e-948c-b95f644cd848)

To start use
```
/usr/bin/dbeaver-ce 
```
🎉 
Connected to mysql using DBeaver 24.1.2
![image](https://github.com/user-attachments/assets/486ca335-c62f-4037-819a-cb68c93a3658)

### Creating database

Created 'test_db' db in dbeaver
![image](https://github.com/user-attachments/assets/c9309587-d2bb-47f9-ae29-e13a3c395a7d)
Put in as name in settings.py
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'test_db',
        'USER': 'root',
        'PASSWORD': 'Sunshine7!',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

Tables in mysql db shown on DBEAVER
![image](https://github.com/user-attachments/assets/ca68ba55-772a-4918-8a38-aac6553e70cb)

## Add job search info to db
![image](https://github.com/user-attachments/assets/c846f9a2-21ac-4d8e-91ce-2536a282fcbf)

🎉 
Table entry being added to db
![image](https://github.com/user-attachments/assets/3d1c28d1-b15d-4c12-a75f-1ab9b357d8a9)

## List applied jobs page

🎉 
Job searches displaying
![image](https://github.com/user-attachments/assets/a3a1916f-6235-427f-a5cc-8a8c3337c044)

## Returns display jobs page when job entered & success message

Using 
```
return redirect(reverse("display_data"))
``` 
In the add_data view brings the user to the job search list when a job search has been entered. 

Going to look into [Code Institutes Toasts guide](https://learn.codeinstitute.net/courses/course-v1:CodeInstitute+EA101+3/courseware/eb05f06e62c64ac89823cc956fcd8191/9b257df92c9e4149bf90203b6c5ae1af/)

Got a toast to work that's linked to main.js

https://www.tutorialrepublic.com/twitter-bootstrap-tutorial/bootstrap-toasts.php

```
<div class="toast bg-primary text-white fade show">
    <div class="toast-header bg-primary text-white">
        <strong class="me-auto"><i class="bi-gift-fill"></i> We miss you!</strong>
        <small>10 mins ago</small>
        <button type="button" class="btn-close btn-close-white" data-bs-dismiss="toast"></button>
    </div>
    <div class="toast-body">
        It's been a long time since you visited us. We've something special for you. <a href="#" class="text-white">Click here!</a>
    </div>
</div>
```

```
<script>
$(document).ready(function(){
    $("#myBtn").click(function(){
        $("#myToast").toast("show");
    });
});
</script>
```
Toast working on main page of site with button
![image](https://github.com/user-attachments/assets/af59e024-bb56-4244-98d3-9ddaa36932ab)
```
document.addEventListener("DOMContentLoaded", function(){
    var btn = document.getElementById("myBtn");
    var element = document.getElementById("myToast");

    // Create toast instance
    var myToast = new bootstrap.Toast(element);

    btn.addEventListener("click", function(){
        myToast.show();
    });
});
```


Going to use [caleb curry's displaying data in html](https://youtu.be/7uVbvKK-AV8?si=wkCfAStJhReGipp1)

Code in job_searches.html
![image](https://github.com/user-attachments/assets/2a19f13f-af04-4792-8f08-15cf8feec886)

Gives this 
![image](https://github.com/user-attachments/assets/7b030827-b805-4dc8-9414-586f1817eb80)

![image](https://github.com/user-attachments/assets/9f856bc6-f14b-4b1d-9992-20002374dd04)

Job searches presenting in columns of 3
![image](https://github.com/user-attachments/assets/e65e785a-14c5-4ac0-97bb-ed5535626a39)

Used this in job_searches.html

```
{% extends "base.html" %}
{% load static %}

{% block page_header %}
    <div class="container header-container">
        <div class="row">
            <div class="col"></div>
        </div>
    </div>
{% endblock %}

{% block content %}
    <div class="overlay" style='background-color: #5cc7f9;'></div>
    <div class="container-fluid">
        <div class="row">
            <div class="col text-center mt-3">
                <h2 class="logo-font">Job Searches</h2>
                {% for c in current_categories %}
                    <a class="category-badge text-decoration-none" href="">
                        <span class="p-2 mt-2 badge badge-white text-black rounded-0 border border-dark">{{ c.friendly_name }}</span>
                    </a>
                {% endfor %}
                <hr class="w-50 mb-1">
            </div>
        </div>
        <div class="row">
            <div class="data-container col-10 offset-1">
                <div class="row mt-1 mb-2">
                <div class="row">
                    {% for data in display_data %}
                        <div class="col-sm-6 col-md-6 col-lg-4 col-xl-4">
                            <div class="card h-100 border-0">
                                <div class="card-body pb-0" style='background-color: #fad3b0'>
				<div class="card-footer pt-0 border-0 text-left" style='background-color: #fad3b0;'>
                                    <div class="row">
                                        <div class="col">
						<ul class='list-unstyled'>
                                            <li class="mb-0 text-left">Date: {{ data.created_at }}</li>
                                            <li class="mb-0 text-left">ORG: {{ data.organisation }}</li>
                                            <li class="mb-0 text-left">URL: {{ data.url }}</li>
                                            <li class="mb-0 text-left">CONTACT: {{ data.contact }}</li>
                                            <li class="mb-0 text-left">ROLE: {{ data.role }}</li>
                                            <li class="mb-0 text-left">TEXT USED: {{ data.text_used }}</li>
                                            <li class="mb-0 text-left">METHOD: {{ data.method }}</li>
                                            <li class="mb-0 text-left">RESPONSE: {{ data.response }}</li>
                                            <li class="mb-0 text-left">{{ data.search_imgs }}</li>
                                            <li class="mb-0 text-left">{{ data.docfile }}</li>
						</ul> 
                                        </div>
                                    </div>
                                </div>
                                </div>
                            </div>
                        </div>
                        {% if forloop.counter|divisibleby:1 %}
                            <div class="col-12 d-sm-none mb-5">
                                <hr>
                            </div>
                        {% endif %}                        
                        {% if forloop.counter|divisibleby:2 %}
                            <div class="col-12 d-none d-sm-block d-md-block d-lg-none mb-5">
                                <hr>
                            </div>
                        {% endif %}
                        {% if forloop.counter|divisibleby:3 %}
                            <div class="col-12 d-none d-lg-block d-xl-none mb-5">
                                <hr>
                            </div>
                        {% endif %}
                        {% if forloop.counter|divisibleby:4 %}
                            <div class="col-12 d-none d-xl-block mb-5">
                                <hr>
                            </div>
                        {% endif %}
                    {% endfor %}
                </div>
            </div>
        </div>
    </div>
{% endblock %}
```


![image](https://github.com/user-attachments/assets/cec2ed8b-64d0-4fac-a42a-98e2100bbcbb)


## Landing Page

Going to follow [SA7MAN Design a portfolio website](https://youtu.be/3e8p0R5-b5A?si=yt_4CUiQNR2TOi27)

* Downloaded compiled CSS & JS from bootstrap
* Downloaded zip from [Line Awesome](https://icons8.com/line-awesome)
* Downloaded from [Animate on scroll](https://michalsnik.github.io/aos/)

After some struggle got style.css to link with index.html through the base.html extension

![image](https://github.com/user-attachments/assets/0185a0fb-b976-4dac-9911-917fbe9672b7)

This is the code I needed in settings.py. In particular the 'STATICFILES_DIRS as this allows {% 'static' css/style.css %} to work in the base template
# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/5.0/howto/static-files/
STATIC_URL = "/static/"
STATIC_ROOT = "~/projects/career:w
/static"
STATICFILES_DIRS = (os.path.join(BASE_DIR, "static"),)

Followed [this](https://github.com/michalsnik/aos/issues/239) & AOS functionality works & all of site appears functional
```
<head>
    <link type="text/css" rel="assets/css/aos.css">
    <script src="assets/js/aos.js"></script>
</head>
<body>
    <div data-aos="fade-up">
         Hello
    </div>
    <script>
        AOS.init();
    </script>
</body>
```
### Job search detail page
To add to view
```
def job_search_detail(request, job_search_id):
    """A view to show job search details"""

    jobdetail = get_object_or_404(Jobsearch, pk=job_search_id)

    context = {
        "jobdetail": jobdetail,
    }
    return render(request, "jobs/job_search_detail.html", context)
```

🎉 job search detail now displaying

Images display using static template
![image](https://github.com/user-attachments/assets/76d152da-0f1e-4535-96f9-e746c464573a)

![image](https://github.com/user-attachments/assets/7ee51d0b-dfff-47b0-bb6f-edb51ef7cb5d)

Using [bootstrap tables](https://getbootstrap.com/docs/4.1/content/tables/)

![image](https://github.com/user-attachments/assets/a7006b94-d5e6-491a-9e8f-1835ce5080c1)

![image](https://github.com/user-attachments/assets/3024dac9-1a24-481b-8d2a-91a81c8fa8ef)

### Present image if it's available

🐛 

into settings.py I got another error that the page wasn't being found. 

looked to [configuring static files](https://djangocentral.com/static-assets-in-django/#google_vignette)
![image](https://github.com/user-attachments/assets/0d499260-d3bd-496a-a3b4-a4c89b6e0bc4)
If I change static to documents in the above then it would work but that would stop other static files like css working. 

![image](https://github.com/user-attachments/assets/0666da87-4568-4851-a1df-6695c0d90837)

Need the request url not to have the id number in it's path. 

It renders when 'static' is in the path
![image](https://github.com/user-attachments/assets/87fff1de-74c3-40eb-b9b3-d8cfaea04372)

Need to change where the files are being sent by django

The path to upload to is set in jobs/models.py
![image](https://github.com/user-attachments/assets/02f4658d-1c5c-441a-8ffc-7c377e72a775)
I've changed this to include the static dir
![image](https://github.com/user-attachments/assets/479e2704-e80f-4177-9376-f42e7fbc3245)
Files now uploading to ~/projects/career/static/documents/2024/07/23
![image](https://github.com/user-attachments/assets/7383fca1-be3f-4954-8ab9-4a6e28e66f51)
Which displays without error
John_Walshe_CV.1_3.pdf
🎉 pdf now presents on detail template
![image](https://github.com/user-attachments/assets/57bf6b90-3936-489b-910b-d0918789125a)

Images path is incorrect
![image](https://github.com/user-attachments/assets/2792338d-ba27-40c4-95d9-04abf71d321e)

Images path was set to none in models.py
![image](https://github.com/user-attachments/assets/cbf55115-ac42-4a22-b695-62da80857530)

Reset to static/images
![image](https://github.com/user-attachments/assets/da4f4732-1f38-41b1-a6f1-daf4c54c1d74)

Image renders with / infront of path
![image](https://github.com/user-attachments/assets/5d2722be-35cd-43e9-ae15-860631d4ac18)


![image](https://github.com/user-attachments/assets/52e2fae7-d6a7-4f25-95c0-23c2a19e66d1)

Job search details template rendering works with the following base.html
```
      {% block content %} {% endblock %} 

```
This works as base.html for jobsearch templates

```
<!doctype html>
<html lang="en" itemscope itemtype="http://schema.org/WebPage">
<head>
<meta charset="UTF-8"> 
<title>Job Searches</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
{% load static %}
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>John Walshe Full Stack Developer</title>
    <link rel="icon" type="image/x-icon" href="{% static 'images/johnwalshesmall-modified.jpg' %}">
   <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.5.0/font/bootstrap-icons.css"> 
     <link rel="stylesheet" href="{% static 'css/aos.css' %}">
      <link rel="stylesheet" href="{% static 'css/style.css' %}">
      <link rel="stylesheet" href="{% static 'css/line-awesome.min.css' %}"> 
</head>

<body data-bs-spy="scroll" data-bs-target=".navbar">




                                       <!-- HTML Meta Tags -->

				 <!-- Google / Search Engine Tags -->
    
 {% block corejs %} {% endblock %}
{% block extra_js %} {% endblock %}
 
{% for message in messages %}
    <div class="alert {{ message.tags }} alert-dismissible shadow fade show" role="alert">
        <button type="button" class="close" data-dismiss="alert" aria-label="Close">
            <span aria-hidden="true">&times;</span>
        </button>
        {{ message | safe }}
    </div>
{% endfor %}

    </head>
    <body>

                                             <!-- NAVBAR -->

    <nav class="navbar2 navbar-expand-lg navbar-dark static-top">
        <div class="container">
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav"
                aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav text-lg-center">

                    <li class="nav-item">
                        <a class="nav-link" href="#home">Home</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#work">Work</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#about">About</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#blog">Activity</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#contact">Contact</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>
                                <!-- //NAVBAR END -->

      <header class="container-fluid fixed-top">
      </header>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js"></script>

      {% block page_header %} {% endblock %} 
      {% block content %} {% endblock %} 
      {% block postloadjs %} 
	  {% endblock %}
    </body>
</html>
```


<--------------------------Job search detail page end---------------------------------------->

## Form Layout 

Crispy Forms
This worked [crispy forms for bootstrap 5](https://github.com/django-crispy-forms/crispy-bootstrap5)

![image](https://github.com/user-attachments/assets/b52ae935-0686-4dd7-972c-cbba1286ea70)

## Display Layout
```
as_crispy_field
```
works for fields in update form 


