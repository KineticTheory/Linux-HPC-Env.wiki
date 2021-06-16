## Basics

* Example: 
  * `> python.exe -m pip install --proxy http://proxyout.whatever.com:8080 --user pipenv`
* Might need to add some python directories to `%PATH%`
  * `> set PATH=%ProgramFiles%\Python38;%APPDATA%\Python\Python38\Scripts;%PATH%`

## Upgrades

* `> python.exe -m pip install --proxy http://proxyout.lanl.gov:8080 --user upgrade pip`

## redmine-gitlab-migrator

```console
$ python.exe -m pip install --proxy http://proxyout.lanl.gov:8080 --user redmine-gitlab-migrator
```