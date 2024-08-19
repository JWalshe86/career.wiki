## Add update functionality to detail view of job search

Inserted btn to update
```
 <a class="btn btn-primary" href="#">Update</a>
```
Created an edit template

Edit jobsearch function in view
```
def edit_jobsearch(request, job_searchid):
    """Edit a plant in the store"""
    if not request.user.is_superuser:
        messages.error(request, "Sorry, only store owners can do that.")
        return redirect(reverse("display_data"))
    jobsearch = get_object_or_404(Jobsearch, pk=job_search_id)
    if request.method == "POST":
        form = JobsearchForm(request.POST, request.FILES, instance=jobsearch)
        if form.is_valid():
            form.save()
            messages.success(request, "Successfully updated jobsearch!")
            return redirect(reverse("jobsearch_detail", args=[jobsearch.id]))
        else:
            messages.error(
                request,
                "Failed to update event. Please ensure the form is valid.",
            )
    else:
        form = JobsearchForm(instance=event)
        messages.info(request, f"You are editing {jobsearch.organisation}")

    template = "jobs/edit_jobsearch.html"
    context = {
        "form": form,
        "jobsearch": jobsearch,
    }

    return render(request, template, context)
```
Add this to the urls
```
 path("edit/<int:jobsearch_id>/", views.edit_jobsearch, name="edit_jobsearch"),
```

🎉 Prefilled edit form now presents
![image](https://github.com/user-attachments/assets/3b129c7c-5ba1-4e84-b0f9-55f7a0b740cb)

![image](https://github.com/user-attachments/assets/b8ce840d-e22a-4215-bb5d-81f8f9900978)

Updated in database
![image](https://github.com/user-attachments/assets/ad62d718-0a43-4cb4-a98d-954625154d3b)

## Reverse Display Job Searches

[display newest to oldest](https://stackoverflow.com/questions/30314741/django-date-query-from-newest-to-oldest)
Placed the following code into the jobsearch model. 
![image](https://github.com/user-attachments/assets/7223cf72-60f6-44f9-9689-1f353288e460)


```
class Meta:
        ordering = ['-created_at']
```
### copy professional links in nav bar

[Copy url to clipboard](https://codepen.io/andrea89/pen/xYJLxG)

```
<div class="background">
<center>
  <button class="clipboard">Click me to copy current Url</button>
  <p>Have you already clicked?</p>
</center>
</div>
```
js
```
var $temp = $("<input>");
var $url = $(location).attr('href');

$('.clipboard').on('click', function() {
  $("body").append($temp);
  $temp.val($url).select();
  document.execCommand("copy");
  $temp.remove();
  $("p").text("URL copied!");
})

```
adding the above js & html worked
![image](https://github.com/user-attachments/assets/a2f1e858-deca-490c-a535-7d1a7bb2b589)

## Not proceeding searches move to bottom of display template

In models.py jobsearches display using class Meta & it's the newest created to top of page
![image](https://github.com/user-attachments/assets/f1f2b74c-62b1-4bcb-a94e-b8a02c48204d)

I want to make it response 'not_proceeding' to bottom of page

The annotate method appears to have worked. Got this idea from [stackoverflow](https://stackoverflow.com/questions/2176346/can-django-orm-do-an-order-by-on-a-specific-value-of-a-column)
![image](https://github.com/user-attachments/assets/0ae4ed0f-90bb-493a-905f-7d1564140f56)
![image](https://github.com/user-attachments/assets/ef9dc8cc-fcd2-40ee-a4b8-251b7a7a6965)

## 3 card display

Changed the col-lg & col-xl to size 2 instead of 4 
![image](https://github.com/user-attachments/assets/6934b690-33c3-4179-9d4a-0d8669d985f6)
![image](https://github.com/user-attachments/assets/5d33c6d3-a885-4a59-852b-27de8b09a677)


## You've already applied for this job message

![image](https://github.com/user-attachments/assets/31f4aac4-250f-48d3-a416-e05fe320f917)
The request.POST gives a dictionary


![image](https://github.com/user-attachments/assets/8e9361ad-890d-49a0-861a-4319ff75bb19)

This code gives the organisation value from add_jobsearch responses
```
def add_jobsearch(request):
    "add data from google sheet"
    if request.method == "POST":
        form = JobsearchForm(request.POST, request.FILES)
        if form.is_valid():
            data = form.save()
            x = request.POST
            print('x', x['organisation'])
            messages.success(request, "Successfully added job application!")
            return redirect(reverse("jobs_searched"))

    else:
        form = JobsearchForm()

    template = "jobs/add_jobsearch.html"

    context = {
        "form" :form,
            }


    return render(request, template, context)

```

This code seems to work for checking if an entry is already in the db
```
def add_jobsearch(request):
    "add data from google sheet"
    if request.method == "POST":
        form = JobsearchForm(request.POST, request.FILES)
        if form.is_valid():
            jobs = Jobsearch.objects.all()
            x = request.POST
            for i in jobs:
                if i.organisation == x['organisation'] and i.role == x['role']:
                    
                    print('all',i.organisation, i.role)
                    print('single',x['organisation'], x['role'])
            data = form.save()
            messages.success(request, "Successfully added job application!")
            return redirect(reverse("jobs_searched"))

    else:
        form = JobsearchForm()

    template = "jobs/add_jobsearch.html"

    context = {
        "form" :form,
            }


    return render(request, template, context)

```

Testing the following code appears successful
```
def add_jobsearch(request):
    "add data from google sheet"
    if request.method == "POST":
        form = JobsearchForm(request.POST, request.FILES)
        if form.is_valid():
            jobs = Jobsearch.objects.all()
            x = request.POST
            for i in jobs:
                if i.organisation == x['organisation'] and i.role == x['role']:
                    messages.warning(request, f"You've already applied for this job on {i.created_at}!")
                    return redirect(reverse('add_jobsearch'))
            data = form.save()
            messages.success(request, "Successfully added job application!")
            return redirect(reverse("jobs_searched"))

    else:
        form = JobsearchForm()

    template = "jobs/add_jobsearch.html"

    context = {
        "form" :form,
            }


    return render(request, template, context)

```
![image](https://github.com/user-attachments/assets/6126be12-f58e-48da-a7c0-f640d61a3f88)

## You've applied for 10 jobs today

Using [Python's get current date module](https://ioflood.com/blog/python-get-current-date/#:~:text=today()%20function%20from%20the,%2DMM%2DDD'%20format.&text=In%20this%20example%2C%20we%20first,to%20get%20the%20current%20date.) I was able to get todays date to print
![image](https://github.com/user-attachments/assets/8860574b-c631-4ea9-a873-b3f7e83d948c)

Changed DateTimeField to just DateField in models.py for adding jobsearch

If today's date equals the date of an entry, using this code the related entries are returned:
![image](https://github.com/user-attachments/assets/93e2d755-38a9-47ed-8b83-b4341f955c26)

🎉 This code appears to work

```
def add_jobsearch(request):
    "add data from google sheet"
    if request.method == "POST":
        form = JobsearchForm(request.POST, request.FILES)
        if form.is_valid():
            jobs = Jobsearch.objects.all()
            x = request.POST
            today = date.today()
            # Alerts if already applied for a role
            count = []
            for i in jobs:
                if i.organisation == x['organisation'] and i.role == x['role']:
                    messages.warning(request, f"You've already applied for this job on {i.created_at}!")
                    return redirect(reverse('add_jobsearch'))
                if i.created_at == today:
                    count.append(1)

            if len(count) > 5:
                 messages.warning(request, f"Today: {today} you've applied for {len(count)} jobs!")

            data = form.save()
            messages.success(request, "Successfully added job application!")
            return redirect(reverse("jobs_searched"))

    else:
        form = JobsearchForm()

    template = "jobs/add_jobsearch.html"

    context = {
        "form" :form,
            }

```
![image](https://github.com/user-attachments/assets/7995fa46-50b9-4d0d-a320-d56a8f150301)


- [] Add no reply 1 week

```
vim static/js/main.js
```

Changed RESPONSE to STATUS
```
STATUS_CHOICES = (
    ('pending', 'PENDING'),
    ('pending1mnt', 'PENDING1MNT'),
    ('not_proceeding', 'NOT_PROCEEDING'),
    ('pre_int_screen', 'PRE_INT_SCREEN'),
    ('interview', 'INTERVIEW'),
    ('offer', 'OFFER'),
    ('appinprog', 'APPINPROG'),
    ('1week', '1WEEK'),
    ('2week', '2WEEK'),
    ('1month', '1MONTH'),
            )

```

![colorstatusextra](img/colorstatusextra.png)
![changepriorities](img/changepriorities.png)



<!--------------------------------------------------------------------------------------------------------------------------------->
- [ ] Add no replys update auto with regards dates e.g. goes pink on 1 week automatically
<!--------------------------------------------------------------------------------------------------------------------------------->

With the following code & the created_at field set to 'DateTimeField' jobs entered in the past week have the status <pendingwk

```
from django.contrib import messages
from django.contrib.auth.decorators import login_required
from django.shortcuts import render, redirect, reverse, get_object_or_404
from django.db.models import Q
from datetime import date, timedelta
from django.conf import settings
from .models import Jobsearch, Lkdata
from .forms import JobsearchForm, DateForm, LkdataForm

@login_required
def jobs_searched(request):
    if request.user.is_superuser:
        """Display jobs searched data"""

        # Get today's date
        today = date.today()

        # Define the date one week ago
        one_week_ago = today - timedelta(days=7)

        # Update status for jobs created in the past week
        # Only update jobs where status is 'pending'
        Jobsearch.objects.filter(
            created_at__gt=one_week_ago,
            status='pending'
        ).update(status='pending<wk')

        # Retrieve all job entries
        jobs = Jobsearch.objects.all()

        # Annotate and order the jobs for display
        jobs = jobs.annotate(
            priority1=Q(status='offer'),
            priority2=Q(status='interview'),
            priority3=Q(status='pre_int_screen'),
            priority4=Q(status='pending<wk'),
            priority6=Q(status='pending<2wk'),
            priority5=Q(status='pending'),
            priority7=Q(status='2week'),
            priority8=Q(status='1month'),
            priority9=Q(status='not_proceeding'),
        ).order_by(
            "-priority1", "-priority2", "-priority3",
            "-priority4", "-priority5", "-priority6",
            "-priority7", "-priority8", "-priority9"
        )

        context = {
            "jobs_searched": jobs,
        }
        return render(request, "jobs/job_searches.html", context)
```

- [x] Dropdown for professional links
```
               <div class="dropdown">
	  <button class="navbar2 text-white dropdown-toggle" type="button" id="dropdownMenuButton1" data-bs-toggle="dropdown" aria-expanded="false">
		Prof Links
	  </button>
	  <ul class="dropdown-menu" aria-labelledby="dropdownMenuButton2">
                    <li class="nav-item">
			    <a class="dropdown-item" href="//www.linkedin.com/in/john-walshe86">LinkedIn</a>
                    </li>
                    <li class="nav-item">
			    <a class="dropdown-item" href="https://github.com/JWalshe86">Github</a>
                    </li>
                    <li class="nav-item">
			    <a class="dropdown-item" href="https://johnwalshecv-622b04707fbb.herokuapp.com/">CV</a>
                    </li>
                    
	  </ul>
	       </div>	
```

- [x] Correct color jobsearch dropdown background
Used `bg-dark` & `text-white` on dropdown classes

- [x] Reduce job searches card height

The following reduces padding by a third:
```
.card-body, .card-footer {
    padding: calc(1rem / 3); /* Reduce the padding by a third */
}
```

- [] Add click if fav to job searched page too

This text prevented data.favourite overflowing the card
```
<div class="card-body pb-0">
    <a href="{% url 'jobsearch_detail' data.id %}">
        <div class="d-flex justify-content-between align-items-center">
            <p class="lead mb-0 text-left font-weight-bold text-truncate" style="flex-shrink: 1; overflow: hidden; white-space: nowrap; text-overflow: ellipsis;">{{ data.name }}</p>
            <span style="flex-shrink: 0;">{{ data.favourite }}</span>
        </div>
    </a>
</div>
```

Explanation:
flex-shrink: 1;: This allows the title (data.name) to shrink if necessary, preventing it from overflowing the card.
overflow: hidden; white-space: nowrap; text-overflow: ellipsis;: These CSS properties ensure that if the title is too long, it will be truncated with an ellipsis (...) instead of overflowing.
flex-shrink: 0;: This ensures that the data.favourite element does not shrink and remains visible on the right.


To add star if favourite == True

```
<div class="card-body pb-0">
    <a href="{% url 'jobsearch_detail' data.id %}">
        <div class="d-flex justify-content-between align-items-center">
            <p class="lead mb-0 text-left font-weight-bold text-truncate">{{ data.name }}</p>
            <span class="ms-2">
                {% if data.favourite %}
                    &#9733;  <!-- Unicode character for a filled star (★) -->
                {% endif %}
            </span>
        </div>
    </a>
</div>
```

![stars](img/stars.png)

- [x] List of default eircodes for areas e.g. Foto Island for Cork, Trinity for Dub

Updated Jobsearch model with Choices for eircode

- [x] oom into Leinster on map by default

```
function initMap(){
    // Coordinates for a central point in Leinster, Ireland (Dublin)
    var leinsterCoords = { lat: 53.3498, lng: -6.2603 }; // Dublin coordinates
    
    var locations = {{ locations|safe }};
    var infoWindow = [];

    map = new google.maps.Map(document.getElementById("map"),{
        center: leinsterCoords, 
        zoom: 8,  // Adjust the zoom level as needed; 8 is a good level for a province
    });

    locations.forEach(function (location){
        var marker = new google.maps.Marker({
            position: {lat: location.lat, lng: location.lng}, 
            map: map, 
            title: location.name
        });

        var infowindow = new google.maps.InfoWindow({
            content: location.name, 
        });

        infoWindow.push(infowindow);

        marker.addListener('click', function(){
            infoWindow.forEach(function(iw){
                iw.close();
            });

            infowindow.open(map, marker);
        });
    });
}
```

Explanation:
leinsterCoords: This variable holds the coordinates for Dublin, which is in Leinster. If you prefer a different location within Leinster, you can replace these coordinates with the latitude and longitude of that location.
zoom: 8: A zoom level of 8 should provide a good view of the Leinster province. You can adjust this value to zoom in or out further.












