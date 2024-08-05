Pushed google api key to github

# Remove sensitive info on github
[remove sensitive info from github](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
```
brew install git-filter-repo
```
This may have been my issue
[git not respecting to ignore .env](https://stackoverflow.com/questions/38983153/git-is-not-respecting-gitignore-instruction-to-ignore-env-files)
```
git rm .env --cached
git commit -m "Stopped tracking .env File"
```

![image](https://github.com/user-attachments/assets/91c07b07-b042-48e1-9e01-c4e6bf91f23a)
.env file no longer displays in github