## Create sign in functionality [Issue 24](https://github.com/JWalshe86/career/issues/24)

Following [LearnDjango article](https://learndjango.com/tutorials/django-login-and-logout-tutorial#:~:text=Log%20In%20Page,-Let's%20make%20our&text=By%20default%2C%20Django%20will%20look,directory%20called%20registration%20within%20it.)

Added 
```
path("accounts/", include("django.contrib.auth.urls")),
```
to the main project dir urls. This should give access to the auth app in settings.py. 

Created templates/registration/login.html and inserted:
```
<!-- templates/registration/login.html -->
<h2>Log In</h2>
<form method="post">
  {% csrf_token %}
  {{ form }}
  <button type="submit">Log In</button>
</form>
```
Login renders on /accounts/login
![image](https://github.com/user-attachments/assets/abc5410a-94de-4d3e-9ac7-091863fe2bfc)

Login prompt & url on main page
![image](https://github.com/user-attachments/assets/5b407041-932b-4c29-9396-b6644b672296)

Logout works
![image](https://github.com/user-attachments/assets/8ed0f3ab-b299-49f2-b012-2c35a4084528)




Can only add [job search if superuser](https://stackoverflow.com/questions/65421561/how-can-i-check-if-an-user-is-superuser-in-django)
In views.py I imported
```
from django.contrib.auth.decorators import login_required 
```
Then added this to the add job search function
```
if request.user.is_superuser:
```
User needs to be logged in as superuser to do anything with job searching now
```
![image](https://github.com/user-attachments/assets/ac7fe583-d23d-41e9-bc35-2ad4746bcd46)

```








![image](https://github.com/user-attachments/assets/a8da6744-ad52-4f69-a605-2314dcc70f85)


