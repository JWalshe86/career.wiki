### success message upon job search update

```
<div class="m-4"> 
  	<p><strong>Note:</strong> By default toasts will automatically hide if you do not set autohide to false.</p> 
	<button type="button" class="btn btn-primary" id="myBtn">Show Toast</button> 
    
     <div class="toast" id="myToast"> 
        <div class="toast-header"> 
             <strong class="me-auto"><i class="bi-gift-fill"></i> We miss you!</strong> 
             <small>11 mins ago</small> 
             <button type="button" class="btn-close" data-bs-dismiss="toast" aria-label="Close"></button> 
         </div> -->
         <div class="toast-body"> 
             It's been a long time since you visited us. We've something special for you. <a href="#">Click here!</a> 
         </div> 
     </div> 
```

Bootstrap Toast needs bootstrap.min.css & bootstrap.min.js to work
```
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet">
```
```
 <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js"></script>
```
🎉 
![image](https://github.com/user-attachments/assets/d5a9d31e-bd8b-4b37-8eb1-06c2484e7628)
This means the base.html extension isn't passing on these links
Added links to base.html & bootstrap functionality passing over to add data template now
![image](https://github.com/user-attachments/assets/5337ede6-62fd-4ecd-9bdc-6469854efa3d)

🐛 The following code in the add_data view isn't working:
```
from django.contrib import messages
```

```
def add_data(request):
    "add data from google sheet"
    if request.method == "POST":
        print('in add_data')
        form = JobsearchForm(request.POST, request.FILES)
        if form.is_valid():
            data = form.save()
            messages.success(request, "Successfully added job application!")
            return redirect(reverse("display_data"))
```

Found solution [here](https://stackoverflow.com/questions/67044129/django-messages-bootstrap-toast-how-to-make-it-work)

Added this to settings.py
```
MESSAGE_TAGS = {
    messages.DEBUG: 'alert-info',
    messages.INFO: 'alert-info',
    messages.SUCCESS: 'alert-success',
    messages.WARNING: 'alert-warning',
    messages.ERROR: 'alert-danger',
}
```
Then this to my base template
```
{% for message in messages %}
    <div class="alert {{ message.tags }} alert-dismissible shadow fade show" role="alert">
        <button type="button" class="close" data-dismiss="alert" aria-label="Close">
            <span aria-hidden="true">&times;</span>
        </button>
        {{ message | safe }}
    </div>
{% endfor %}
```




🎉 Toasts working now
![image](https://github.com/user-attachments/assets/e13f32ef-420b-430f-b10a-525eef031cdf)

Clicking close on the messages now works. Answer found using chatgpt
"If you're using Bootstrap 5, ensure that Popper.js is included, and you might also need to check if you’re using the correct data attributes (data-bs-* instead of data-*)."



