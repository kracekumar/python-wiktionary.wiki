### Why

This webapp was created during wikipedia camp in 2012. We expect user to be comfortable with shell.

### Requirements

- Ubuntu with Python 2.7.x. 
```
➜  ~  python --version
Python 2.7.6

```
- [Pip](https://pip.pypa.io/en/latest/installing.html) is python package manager like `apt-get` for ubuntu. Run `sudo apt-get install python-pip` to install `pip`.
- Install Python headers which other libraries requires. Run ` sudo apt-get install python-dev
`.
- Download the source code `https://github.com/kracekumar/python-wiktionary/archive/master.zip`.
- Unzip the source code. Run ` unzip master.zip `.
- cd into the source code directory. Run 

```
➜  ~  cd python-wiktionary-master 
➜  python-wiktionary-master  ls 
circus.conf  instance  m2wsgi_server.py  mongrel2  mongrel2.conf  Procfile  README  requirements.txt  runserver.py  wiktionary  wiktionary.json

```
- Run `sudo apt-get install pandoc`
- Install all python dependencies required. Run following commands
```
sudo pip install -U setuptools
sudo pip install -r requirements.txt
```
- Run `cp instance/settings-sample.py instance/settings.py`.
- Open `instance/settings.py` in your favorite text editor.
