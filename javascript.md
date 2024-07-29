## Change job displays red when response is not proceeding

static/js/main.js linked to jobs searched page
![image](https://github.com/user-attachments/assets/00ca152d-c27c-4948-ba9c-0fd22df59d9e)

Jquery works when inputted directly to job_searches.html
$(".card.h-100.border-0").css( "background-color", "red" );
![image](https://github.com/user-attachments/assets/c22fe0d8-f19e-4c5f-95ea-477cb0465bf1)

Jquery renders in main.js using [this](https://www.educative.io/answers/how-to-use-jquery-in-javascript-file)
![image](https://github.com/user-attachments/assets/1d364cda-1eb4-42b9-afe1-dca34f4e0e43)


```
$(document).ready(function (){
    $('h1').click(function(){
        $('h1').text(`It's not magic, it's jQuery`).css('color', 'Green')
    })
})
```

using $(document).ready the jquery in the main.js works correctly now
![image](https://github.com/user-attachments/assets/271e922c-565b-404e-868a-447fb99086d3)


