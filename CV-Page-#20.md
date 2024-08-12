# [Build A Digital Resume](https://youtu.be/BXAeMICmUSQ?si=0tV3uiYiOzvNjLma)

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

