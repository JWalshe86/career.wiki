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

