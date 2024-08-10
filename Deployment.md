# Deploy to heroku

Created Profile with following code 
```
web: gunicorn core.wsgi  
```

Added the heroku/python buildpack

Added these config vars:
![image](https://github.com/user-attachments/assets/90148237-a00e-49b1-aa0e-72d3007796ef)

![image](https://github.com/user-attachments/assets/a10f88f7-aada-4727-af56-29fa5f8b4ce4)

https://whitenoise.readthedocs.io/en/stable/django.html
whitenoise worked
![image](https://github.com/user-attachments/assets/d9579a5a-9219-427a-ab70-635dc9a07a2f)


## BUG: Postgres Value error
```
Cannot accept list of column references or list of columns for both `x` and `y`.
```
![image](https://github.com/user-attachments/assets/24889bb7-d478-4f3f-9109-5cad5260ced2)

Was able to reproduce locally, by connecting to postgres db

Importing pgadmin from pypy
```
pip install pgadmin4
Username = jwalshedev@gmail.com & password is the default

```
![image](https://github.com/user-attachments/assets/67c98490-84b8-446f-b309-adf26da13904)





