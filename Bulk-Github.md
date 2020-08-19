- [Making Changes](#making-changes)
- [Pull Requests](#pull-requests)
- [Dealing with secrets](#dealing-with-secrets)
- [Creating releases](#creating-releases)
- [skare3-bulk](#skare3-bulk)

# Making Changes

This is an example of how I dealt with many repositories at the same time. Honestly, each time I have done something different, so this is just an example. Some times I used more or less python/bash. In all cases, I first created a file called `git_repositories` that looks like this (but with more lines):
```
sot/Chandra.Maneuver
sot/Chandra.Time
sot/Quaternion
```

The following lines clone the repositories and make the changes. The [skare3-bulk](#skare3-bulk) script is basically the same as a `for` loop, nothing fancy.
```bash
for p in `cat git_repositories`; do echo $p; mkdir -p $(dirname ${p}); git clone git@github.com:${p}.git ${p}; done;
for p in `cat git_repositories`; do mkdir -p $p/.github/workflows; done;
for p in `cat git_repositories`; do cp build_linux.yml $p/.github/workflows/build.yml; done;
for p in `cat mac_os_packages`; do cat build_mac.yml >> $p/.github/workflows/build.yml; done;
for p in `cat git_repositories`; do cp release.yml $p/.github/workflows/; done;
for p in `cat git_repositories`; do cp pull_request_template.md $p/.github/; done;
skare3-bulk git co -b auto_build
skare3-bulk git add .github
skare3-bulk git ci . -m 'added workflows'
skare3-bulk git push --set-upstream origin auto_build
```

# Pull Requests

and this creates and merges the pull requests (this or some custom python script): 
```bash
skare3-create-issue --user javierggt --repository sot/skare3 --title 'Add github actions to ska packages' --body 'As the title says: we will be adding automated actions to ska packages, and this is the uber-issue'
for p in `cat git_repositories`; do skare3-create-pr --user javierggt --repository ${p} --title 'Setting up automated builds' --head auto_build --base master --body 'This PR implements what is described in sot/skare3/issues/295'; done;
for p in `cat git_repositories`; do skare3-merge-pr --user javierggt --repository ${p} --head sot:auto_build; done;
```

In some one-of cases, I have made a script. For example, to append an issue at the end of a collection of PRs:

```python
pulls = [['sot/Chandra.Time', '49'],
         ['sot/Ska.Numpy', '10'],
         ['sot/aca_view', '52'],
         ['sot/acdc', '54'],
         ['sot/eng_archive', '199'],
         ['sot/kadi', '188'],
         ['sot/ska_sync', '19'],
         ['sot/skare3_tools', '45'],
         ['sot/sparkles', '145'],
         ['sot/testr', '26']]

for owner_repo, pull_number in pulls:
    try:
        repository = github.Repository(owner_repo)
        r = repository.pull_requests(pull_number=pull_number)[0]
        if not r['response']['ok']:
            print(f'{owner_repo} pull not found')
            continue
        body = r['body']+'\n\nIssue sot/skare3/issues/433'
        r = repository.pull_requests.edit(pull_number=pull_number, body=body)
        if not r['response']['ok']:
            print(f'could not edit {owner_repo}')
    except:
        print(f'{owner_repo} failed')
```

and to merge them:
```python
for owner_repo, pull_number in pulls:
    try:
        repository = github.Repository(owner_repo)
        r = repository.pull_requests(pull_number=pull_number)[0]
        if not r['response']['ok']:
            print(f'{owner_repo} pull not found')
            continue
        if r['state'] == 'closed':
            print(f'{owner_repo} pull is already closed')
            continue
        if r['state'] == 'merged':
            print(f'{owner_repo} pull is already merged')
            continue

        sha = repository.branches(branch='workflow')['commit']['sha']
        commit_title = f"Merge pull request #{r['number']} from sot/workflow"
        r = repository.pull_requests.merge(pull_number=pull_number,
                                           commit_title=commit_title,
                                           commit_message=commit_title,
                                           sha=sha
        )
        if not r['response']['ok']:
            print(f'could not close {owner_repo}')
    except:
        print(f'{owner_repo} failed')
```

# Creating releases

Making a release is as simple as this:
```python
from skare3_tools.github import github
github.init('javierggt')
repository = github.Repository('javierggt/api_testing')
repository.releases.create(tag_name='1.0.6', name='1.0.6', body='description goes here')
```

So far I do not have a script to do it. I once used this:

```python
import json
import re
from jinja2 import Environment, PackageLoader, select_autoescape
from skare3_tools.github import Repository

env = Environment(
    loader=PackageLoader('skare3_tools', 'templates'),
    autoescape=select_autoescape(['html', 'xml'])
)
template = env.get_template('merge_msg.tpl')

packages = [
    ('acis_taco', 'minor', 'Relevant change is PR#13'),
    ('Quaternion', 'minor', ''),
    ('xija', 'minor', 'Relevant change is PR#48'),
    ('Ska.DBI', 'patch', ''),
    ('Ska.File', 'patch', ''),
    ('Ska.Matplotlib', 'patch', ''),
    ('Ska.Numpy', 'patch', ''),
    ('Ska.ParseCM', 'patch', ''),
    ('Ska.Sun', 'patch', ''),
    ('Ska.arc5gl', 'patch', ''),
    ('Ska.astro', 'patch', ''),
    ('Ska.ftp', 'patch', ''),
    ('Ska.quatutil', 'patch', ''),
    ('Ska.tdb', 'patch', ''),
    ('acdc', 'patch', ''),
    ('annie', 'patch', ''),
    ('chandra_aca', 'patch', ''),
    ('cmd_states', 'patch', ''),
    ('cxotime', 'patch', ''),
    ('hopper', 'patch', ''),
    ('maude', 'patch', ''),
    ('parse_cm', 'patch', ''),
    ('proseco', 'patch', ''),
    ('pyyaks', 'patch', ''),
    ('ska_path', 'patch', ''),
    ('starcheck', 'patch', ''),
    ('tables3_api', 'patch', ''),
    ('testr', 'patch', '')
    ]

with open('repository_info.json', 'r') as f:
    package_info = sorted(json.load(f), key=lambda p: p['name'])
    package_info = {p['name']:p for p in package_info}


def bump(version, level):
    # a function to bump the version
    m = re.match('(?P<major>[0-9]+)\.(?P<minor>[0-9]+)(\.(?P<patch>[0-9]+))?', version)
    version = {k:(int(v) if v else 0) for k,v in m.groupdict().items()}
    version[level] +=1
    if level == 'major':
        version['minor'] = 0
        version['patch'] = 0
    if level == 'minor':
        version['patch'] = 0
    return '{major}.{minor}.{patch}'.format(**version)

# this loop iterates over packages, printing old version, new version and release description
skare3_repo = Repository('sot', 'skare3')
for package, level, comments in packages:
    if package not in package_info:
        continue
    package = package_info[package]
    version = bump(package['last_tag'], level)
    body = template.render(version=version, package=package, comments=comments)
    print('='*120)
    print(f'{package["name"]}: {package["last_tag"]} -> {version}')
    print(body)
    # this is a prompt so I sign off one by one
    while True:
        ok = input('ok? y/n [y]')
        ok = ok.strip().lower()
        if ok == '':
            ok = 'y'
        if ok in ['y', 'n']:
            ok = True if ok == 'y' else False
            break
    if ok:
        # create a skare3 issue
        skare3_repo.issues.create(title=f'Update {package["name"]} to {version}', body=body, labels=['Package update'])
        # create the release
        Repository(package["owner"], package["name"]).releases.create(tag_name=version, name=f'Release {version}', body=body)

```

# Dealing with secrets

Github does not provide an API to add/remove secrets. I wrote a script that uses selenium to do it. With this script I can do:
```bash
repositories=`awk '{print "sot/"$1}' git_repositories`
skare3-add-secrets --user javierggt $repositories
```

The previous line assumes that there is a file called `secrets.json` or `secrets.yaml` in the same directory. This file name can be given in the command line.

## example secrets files
JSON:
```javascript
{
  "GIT_PASSWORD": "password1",
  "PASSWORD": "password2",
  "GDRIVE_CREDENTIALS": {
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
}
```

YAML:
```yaml
GIT_PASSWORD: password1
PASSWORD: password2
GDRIVE_CREDENTIALS: {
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

# skare3-bulk

I use skare3-bulk interactively (I did not run the previous lines in a script, I did it one by one). For example, this is how I check the status of the repositories:
```bash
(ska3) javierg auto_build $ skare3-bulk git status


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
