# [Add daily weekly task checklist to dashboard](https://github.com/JWalshe86/career/wiki/43-tasks)


![cord.coexamp](img/cord.coexamp.png)



```
- [] Direct email 1 job daily
- [] Publish one code article weekly on linkedin
- [] Share personal website this month
- [] Meaningfully engage with others post once weekly
```

[Denis Ivy: To Do App](https://youtu.be/4RWFvXDUmjo?si=sTOtVp01OXH1Xc70)
```
python3 manage.py startapp tasks
```

Model
```
class Task(models.Model):
    title = models.CharField(max_length=200)
    complete = models.BooleanField(default=False)
    created = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```





