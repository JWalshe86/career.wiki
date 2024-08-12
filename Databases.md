# Heroku Database Postgres

Type into terminal
```
pgadmin4
```
Username = jwalshedev@gmail.com  Password = default
User postgres & password default

To view or modify data, right click on a table or view name in the Object Explorer. When the context menu opens, use the View/Edit Data menu to specify the number of rows you would like to display in the editor panel.

This shows not data for jobsearch
![image](https://github.com/user-attachments/assets/00696bff-2483-4b79-bcf5-195c2e1b94ad)

[Dropped all postgres tables](https://www.youtube.com/watch?v=KbHMsxFgeWY)

All working on heroku now 

🎉 🎉 🎉 
![image](https://github.com/user-attachments/assets/5e75205f-98eb-463c-803d-770c2b0070c1)

I had to grant all permissions to the encrypted heroku user 
```
GRANT CONNECT ON DATABASE postgres TO u49a84fn70nj9o; 
```
Then give it a password
```
ALTER USER postgres with encrypted password 'Sunshine7!';
```
*** psql on the terminal seems to have given these commands automatically






![image](https://github.com/user-attachments/assets/38327de4-c672-49b0-92a4-f7dda43dcf16)


