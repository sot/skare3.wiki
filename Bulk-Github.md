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