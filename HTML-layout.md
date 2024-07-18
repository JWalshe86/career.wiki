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
                    <div class="col-12 col-md-6 my-auto order-md-last d-flex justify-content-center justify-content-md-end">
                        <div class="sort-select-wrapper w-50">
                            <select id="sort-selector" class="custom-select custom-select-sm rounded-0 border border-{% if current_sorting != 'None_None' %}info{% else %}black{% endif %}">
                                <option value="reset" {% if current_sorting == 'None_None' %}selected{% endif %}>Sort by...</option>
                                <option value="price_asc" {% if current_sorting == 'price_asc' %}selected{% endif %}>Price (low to high)</option>
                                <option value="price_desc" {% if current_sorting == 'price_desc' %}selected{% endif %}>Price (high to low)</option>
                                <option value="rating_asc" {% if current_sorting == 'rating_asc' %}selected{% endif %}>Rating (low to high)</option>
                                <option value="rating_desc" {% if current_sorting == 'rating_desc' %}selected{% endif %}>Rating (high to low)</option>
                                <option value="name_asc" {% if current_sorting == 'name_asc' %}selected{% endif %}>Name (A-Z)</option>
                                <option value="name_desc" {% if current_sorting == 'name_desc' %}selected{% endif %}>Name (Z-A)</option>
                                <option value="category_asc" {% if current_sorting == 'category_asc' %}selected{% endif %}>Category (A-Z)</option>
                                <option value="category_desc" {% if current_sorting == 'category_desc' %}selected{% endif %}>Category (Z-A)</option>
                            </select>
                        </div>
                    </div>
                    <div class="col-12 col-md-6 order-md-first">
                        <p class="text-muted mt-3 text-center text-md-left">
                            {% if search_term or current_categories or current_sorting != 'None_None' %}
                                <span class="small"><a href="">Products Home</a> | </span>
                            {% endif %}
                            {{ datas|length }} Products{% if search_term %} found for <strong>"{{ search_term }}"</strong>{% endif %}
                        </p>
                    </div>
                </div>
                <div class="row">
                    {% for data in display_data %}
                        <div class="col-sm-6 col-md-6 col-lg-4 col-xl-3">
                            <div class="card h-100 border-0">
                                {% if data.image %}
                                <a href="">
                                    <img class="card-img-top img-fluid" src="" alt="{{ data.name }}">
                                </a>
                                {% else %}
                                <a href="">
                                    <img class="card-img-top img-fluid" src="{{ MEDIA_URL }}noimage.png" alt="{{ data.name }}">
                                </a>
                                {% endif %}
                                <div class="card-body pb-0" style='background-color: #fad3b0'>
                                    <p class="mb-0">{{ data.name }}</p>
                                </div>
				<div class="card-footer pt-0 border-0 text-left" style='background-color: #fad3b0;'>
                                    <div class="row">
                                        <div class="col">
                                            <p class="mb-0 text-left font-weight-bold">{{ data.created_at }}</p>
                                            <p class="mb-0 text-left font-weight-bold">{{ data.organisation }}</p>
                                            <p class="mb-0 text-left font-weight-bold">{{ data.url }}</p>
                                            <p class="mb-0 text-left font-weight-bold">{{ data.contact }}</p>
                                            <p class="mb-0 text-left font-weight-bold">{{ data.role }}</p>
                                            <p class="mb-0 text-left font-weight-bold">{{ data.text_used }}</p>
                                            <p class="mb-0 text-left font-weight-bold">{{ data.method }}</p>
                                            <p class="mb-0 text-left font-weight-bold">{{ data.response }}</p>
                                            <p class="mb-0 text-left font-weight-bold">{{ data.search_imgs }}</p>
                                            <p class="mb-0 text-left font-weight-bold">{{ data.docfile }}</p>
                                            {% if data.category %}
                                            <p class="small mt-1 mb-0">
                                                <a class="text-muted" href="">
                                                    <i class="fas fa-tag mr-1"></i>{{ data.category.friendly_name }}
                                                </a>
                                            </p>
                                            {% endif %}
					    {% if request.user.is_superuser %}
					    <small class="ml-3">
                                                    <a href="">Edit</a> | 
                                                    <a class="text-danger" href="">Delete</a>
                                                </small>


					    {% endif  %}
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

{% block postloadjs %}
    {{ block.super }}
    <script>
		$('.btt-link').click(function(e) {
			window.scrollTo(0,0)
		})
	</script>
    
    <script>
        $('#sort-selector').change(function() {
            var selector = $(this);
            var currentUrl = new URL(window.location);

            var selectedVal = selector.val();
            if(selectedVal != "reset"){
                var sort = selectedVal.split("_")[0];
                var direction = selectedVal.split("_")[1];

                currentUrl.searchParams.set("sort", sort);
                currentUrl.searchParams.set("direction", direction);

                window.location.replace(currentUrl);
            } else {
                currentUrl.searchParams.delete("sort");
                currentUrl.searchParams.delete("direction");

                window.location.replace(currentUrl);
            }
        })
    </script>
{% endblock %}
```










