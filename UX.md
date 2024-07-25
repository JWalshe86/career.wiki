## Add update functionality to detail view of job search

Inserted btn to update
```
 <a class="btn btn-primary" href="#">Update</a>
```
Created an edit template

Edit jobsearch function in view
```
@login_required
def edit_jobsearch(request, job_search_id):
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



