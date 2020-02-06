This is an example of how I dealt with many repositories at the same time. I first create a file called `git_repositories` that looks like this (but with many more):
```
Chandra.Maneuver
Chandra.Time
Quaternion
```

The following lines clone the repositories and make the changes. The `skare3-bulk` script is basically the same as the `for` loop.
```bash
for p in `cat git_repositories`; do echo $p; git clone git@github.com:sot/${p}.git; done;
for p in `cat git_repositories`; do mkdir -p $p/.github/workflows; done;
for p in `cat git_repositories`; do cp build_linux.yml $p/.github/workflows/build.yml; done;
for p in `cat git_repositories`; do cat build_mac.yml >> $p/.github/workflows/build.yml; done;
for p in `cat git_repositories`; do cp release.yml $p/.github/workflows/; done;
skare3-bulk git add .github
skare3-bulk git co -b auto_build
skare3-bulk git ci . -m 'added workflows'
git push --set-upstream origin auto_build
```

I use skare-bulk interactively (I did not run the previous lines in a script, I did it one by one). For example, this is how I check the status of the repositories:
```bash
(ska3) javierg crap $ skare3-bulk git status


Chandra.Maneuver
----------------
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   .github/workflows/build.yml
	new file:   .github/workflows/release.yml



Chandra.Time
------------
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   .github/workflows/build.yml
	new file:   .github/workflows/release.yml



Quaternion
----------
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   .github/workflows/build.yml
	new file:   .github/workflows/release.yml
```


# example secrets file
```
GIT_PASSWORD: password1
CONDA_PASSWORD: password2
GOOGLE_DRIVE_CREDENTIALS: {
  "type": "service_account",
  "project_id": "project name",
  "private_key_id": "private key",
  "private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
  "client_email": "ska-builder@...",
  "client_id": "234239487234986",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/..."
}
```