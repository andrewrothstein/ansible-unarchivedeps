andrewrothstein.unarchivedeps
==============
![Build Status](https://github.com/andrewrothstein/ansible-unarchivedeps/actions/workflows/build.yml/badge.svg)

Dependencies for either the Ansible unarchive or win_unzip module, et. al.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.unarchivedeps
  src: https://github.com/andrewrothstein/ansible-unarchivedeps.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-unarchivedeps/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.unarchivedeps
```

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.unarchivedeps
```

License
-------

MIT

Author Information
------------------

* Andrew Rothstein <andrew.rothstein@gmail.com>
* Victor Michel <victormichel95@gmail.com>
