There are [a few options](https://github.com/mafrosis/jira-offline#authentication-to-jira) for authenticating with Jira, this guide is about configuring Jira itself with an [Application Link](https://confluence.atlassian.com/adminjiraserver/using-applinks-to-link-to-other-applications-938846918.html), with the appropriate settings for `jira-offline` to authenticate.

Jira uses oAuth1 only, so requires a shared secret in the form of a private key. This is less than ideal, but it's all we've got.

*NB: You will need to be a Jira administrator for this!*


## Generate a public/private keypair

1. Run the following to create a private key:

`openssl genrsa -out jira-offline.pem 1024`

2. Run the following to create a self-signed certificate, entering sensible words when prompted:

`openssl req -newkey rsa:1024 -x509 -key jira-offline.pem -out jira-offline.cer -days 1000`


## Create the Application Link

Head to the correct admin section for `Admin menu > Applications > Application Links`

1. Enter the following URL and hit "Create new Link".

`http://github.com/mafrosis/jira-offline`

2. Override the warning dialog by checking the `Use this URL` box, and hitting "Continue".

3. Enter `jira-offline` as the "Application Name", "Application Type" should be "Generic Application". Hit "Continue".

4. Your Application Link should be created.


## Configure the Incoming oAuth settings on the Application Link

1. Click the pen icon on the Application Link to configure it.

2. Select "Incoming Authentication".

3. Enter `jira-offline` as both "Consumer Key" and "Consumer Name".

4. Copy/paste the contents of `jira-offline.cer` into the "Public Key" field.

5. Hit Save.