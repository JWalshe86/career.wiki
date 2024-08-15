# Integrate gmail api #42

[Google Gmail API Anthony Brunson](https://youtu.be/j_ilbyXwIzI?si=S7s5e3yXyhzltaiP)


Go to career project
```
xdg-open https://console.cloud.google.com/home/dashboard?project=career-429216
```
* Search `gmail api` in the search bar
* Click enable
* Go back to `gmail api` and click on `tutorials & documentation`
* Click on `quickstarts` and `python`
* Install the Google client library for python:
```
pip install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib
```

Error:
![image](https://github.com/user-attachments/assets/a1a6726c-d140-4aae-a1ec-a775d213bade)

```
touch quickstart.py
```

Insert:
```
import os.path

from google.auth.transport.requests import Request
from google.oauth2.credentials import Credentials
from google_auth_oauthlib.flow import InstalledAppFlow
from googleapiclient.discovery import build
from googleapiclient.errors import HttpError

# If modifying these scopes, delete the file token.json.
SCOPES = ["https://www.googleapis.com/auth/gmail.readonly"]


def main():
  """ Shows basic usage of the Gmail API.
  Lists the user's Gmail labels.
  """
  creds = None
  # The file token.json stores the user's access and refresh tokens, and is
  # created automatically when the authorization flow completes for the first
  # time.
  if os.path.exists("token.json"):
    creds = Credentials.from_authorized_user_file("token.json", SCOPES)
  # If there are no (valid) credentials available, let the user log in.
  if not creds or not creds.valid:
    if creds and creds.expired and creds.refresh_token:
      creds.refresh(Request())
    else:
      flow = InstalledAppFlow.from_client_secrets_file(
          "credentials.json", SCOPES
      )
      creds = flow.run_local_server(port=0)
    # Save the credentials for the next run
    with open("token.json", "w") as token:
      token.write(creds.to_json())

  try:
    # Call the Gmail API
    service = build("gmail", "v1", credentials=creds)
    results = service.users().labels().list(userId="me").execute()
    labels = results.get("labels", [])

    if not labels:
      print("No labels found.")
      return
    print("Labels:")
    for label in labels:
      print(label["name"])

  except HttpError as error:
    # TODO(developer) - Handle errors from gmail API.
    print(f"An error occurred: {error}")


if __name__ == "__main__":
  main()
```
![image](https://github.com/user-attachments/assets/1f89ad0d-4ca4-448a-bf52-e032a1cee6e3)
![test](img/test.png)

