# [Build A Digital Resume](https://youtu.be/BXAeMICmUSQ?si=0tV3uiYiOzvNjLma)

[Sven-Bo Github](https://github.com/Sven-Bo/digital-resume-template-streamlit)

```
pip install streamlit Pillow
```

Created a cv.css file in assets
```
z ~/projects/career/assets/css
```
CV info in 
```
z ~/projects/career/assets/docs
```
app.py in root dir

* Path Settings
```
# --- PATH SETTINGS ----
# creates starting point of app as the current dir
current_dir = Path(__file__).parent if "__file__" in locals() else Path.cwd()
css_file = current_dir / "assets" / "css" / "cv.css"
resume_file = current_dir / "assets" / "docs" / "JohnWalsheCVpdf.pdf"

```
run file using
```
streamlit run app.py
```
To use streamlit's native styling option created a folder in root .streamlit & made a config.toml file
Re-run streamlit to apply changes
Procfile
```
web: sh setup.sh && streamlit run app.py
```


## [Deploy to Heroku](https://youtu.be/nJHrSvYxzjE?si=ZtcfGmOGpFI03FEP)

[Gilbert Tennors blog post on deploying Streamlit to Heroku]([https://gilberttanner.com/blog/deploy...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqa2ZIdHBpMWJBZXhsWURQd3BkRE5icExXY2U0UXxBQ3Jtc0ttajNwS09vR0h5YTNYX1YyQjNvc3dYRmVZdS1TZHhkVFd0SFd1dEMxYUN1bThFcHFIMkVSVU9mMTNFZW1QTUptQkN3UkVlZ09ucTVQZlloU2lqZC1fSHY0Q2RFN0VETVhER3J0b092cVFnRDFLUFJqUQ&q=https%3A%2F%2Fgilberttanner.com%2Fblog%2Fdeploying-your-streamlit-dashboard-with-heroku&v=nJHrSvYxzjE)_

Didn't get greenset error when removed specific version for it in requirements.txt

Deploys to Heroku but only if deployed separately to career main app
![image](https://github.com/user-attachments/assets/21656d71-1818-44b4-bc8c-cf796fd53f24)



