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
## create_issue.py
```python
#!/usr/bin/env python3

import sys
from skare3_tools import github


title = ''
description = """
"""

repository = github.Repository(sys.argv[1])
repository.issues.create(title=title,
                         description=description)
```

## create_pr.py
```python
#!/usr/bin/env python3

import sys
from skare3_tools import github


title = ''
head = ''
base = ''
body = """
"""

repository = github.Repository(sys.argv[1])
repository.pull_requests.create(title=title,
                                head=head,
                                base=base,
                                body=body)
```

## bulk
```python
#!/usr/bin/env python3

import argparse
import subprocess

def parser():
    parse = argparse.ArgumentParser()
    parse.add_argument('cmd', nargs='+')
    parse.add_argument('--repositories', default='git_repositories')
    return parse

def main():
    args, extra = parser().parse_known_args()
    args.cmd += extra
    packages = [l.strip() for l in open(args.repositories).readlines()]
    for package in packages:
        header = f"\n\n{package}\n{'-'*len(package)}"""
        print(header)
        try:
            subprocess.check_call(args.cmd, cwd=package)
        except Exception as e:
            print('fail', e)

if __name__ == '__main__':
    main()
```