# Heroku Database Postgres

## settings.py settings for pg db local & heroku

```
# Database
# https://docs.djangoproject.com/en/5.0/ref/settings/#databases

if "DATABASE_URL" in os.environ:
    DATABASES = {"default": dj_database_url.parse(os.environ.get("DATABASE_URL"))}
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': 'd539b1lf93j941',
            'USER': 'u49a84fn70nj9o',
            'PASSWORD':'pfd06cbf442bb444875c0b8a03a29c5ac62151d659c19da3582df4e283f4150c9',
            'HOST': 'c9tiftt16dc3eo.cluster-czz5s0kz4scl.eu-west-1.rds.amazonaws.com',
            'PORT': '5432',
    }
    }	

else:
    DATABASES = {
        "default": {
            "ENGINE": "django.db.backends.mysql",
            'NAME': 'test_db',
            'USER': 'root',
            'PASSWORD': 'Sunshine7!',
            'HOST': 'localhost',
            'PORT': '3306',
                 
        }
    }
```














Type into terminal
```
pgadmin4
```
Username = jwalshedev@gmail.com  Password = default
User postgres & password default

To view or modify data, right click on a table or view name in the Object Explorer. When the context menu opens, use the View/Edit Data menu to specify the number of rows you would like to display in the editor panel.

This shows not data for jobsearch
![image](https://github.com/user-attachments/assets/00696bff-2483-4b79-bcf5-195c2e1b94ad)

[Dropped all postgres tables](https://www.youtube.com/watch?v=KbHMsxFgeWY)

All working on heroku now 

🎉 🎉 🎉 
![image](https://github.com/user-attachments/assets/5e75205f-98eb-463c-803d-770c2b0070c1)

I had to grant all permissions to the encrypted heroku user 
```
GRANT CONNECT ON DATABASE postgres TO u49a84fn70nj9o; 
```
Then give it a password
```
ALTER USER postgres with encrypted password 'Sunshine7!';
```
*** psql on the terminal seems to have given these commands automatically


![image](https://github.com/user-attachments/assets/38327de4-c672-49b0-92a4-f7dda43dcf16)

```
import pprint  # Makes it sooo pretty :)
from django.db import connection
print(pprint.pformat(connection.settings_dict))
```
Shows a different db is being used...
![image](https://github.com/user-attachments/assets/83457c07-02c8-47a8-8ff0-6463c8dc499c)


## [Connect to heroku db using pgadmin](https://stackoverflow.com/questions/11769860/connect-to-a-heroku-database-with-pgadmin)
Heroku has a page with all postgres db settings.

![image](https://github.com/user-attachments/assets/45efc002-620d-4a6b-adf2-b8135c6cf7ec)


Found data relating to heroku & local in pgadmin
![image](https://github.com/user-attachments/assets/ee5bacf3-a22e-4def-9857-6ea9929af49d)

Changes made in UI now reflected in pgadmin
![image](https://github.com/user-attachments/assets/35033760-5c8b-454d-b3dd-347768bf5ef8)
