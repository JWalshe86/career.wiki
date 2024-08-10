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
```
User does not have CONNECT privledge
```
![image](https://github.com/user-attachments/assets/1dfca500-a463-46e4-af3a-76b5011fd675)


![image](https://github.com/user-attachments/assets/1139d63f-044b-4d32-ad76-2354022d0c90)

[stackoverflow on CONNECT issue](https://stackoverflow.com/questions/39169264/pgadmin-getting-detail-user-does-not-have-connect-privilege-error)

Entering psql in linux
```
 sudo -u postgres psql
```

🎉 In!
![image](https://github.com/user-attachments/assets/fd267e79-8832-4b88-b86b-d43d691fa8c3)

I think the 0.0.0.0.0:5432 here should be 127.0.0.1

![image](https://github.com/user-attachments/assets/fecb7ce7-74b8-4221-b02e-528b2502a0ad)

Can see tables now
![image](https://github.com/user-attachments/assets/5eb96f1f-b2b2-49d4-98be-f2d026f13247)
User: postgres
Password: default
Name - d539b1lf93j941
Host - localhost

I'd followed this
![image](https://github.com/user-attachments/assets/b098db0f-d81c-476a-a580-f238bb5ff9a5)

This removes error
![image](https://github.com/user-attachments/assets/e311b682-58cd-4588-909e-265ebe2c32f9)
but map & tables don't display





