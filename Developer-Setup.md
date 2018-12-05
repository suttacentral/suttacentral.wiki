# GUYS, maybe You would like to update this???
OUTDATED!!! Please use [README](https://github.com/suttacentral/next-sc#11-running-the-project) instead.

## Install a python environment

Install pyenv and pyenv-virtualenv: https://github.com/pyenv/pyenv-installer

Install dependencies if needed
```
sudo apt-get install -y build-essential libbz2-dev libssl-dev libreadline-dev libsqlite3-dev tk-dev
```

Then run:

```
pyenv install 3.6.1
pyenv virtualenv 3.6.1 next-sc
```

## Clone repository in desired location, using

```
git clone git@github.com:suttacentral/next-sc.git
```

Setup python environment for the project folder
```
cd next-sc
pyenv local next-sc
pip install -r python-requirements.txt
```

## Run python server

Run the flask development server from the next-sc folder using:
```
./server/app.py
```
By default it will serve on http://127.0.0.1:5000/
