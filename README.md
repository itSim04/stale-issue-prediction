# Issue Staleness Analysis & Prediction

## Restore The Data Dump

Run the following command on the *.archive file to restore the data dump:

```bash
mongorestore --gzip --archive=mongodump-JiraReposAnon.archive
```

## Set up environment

To set up the environment on Linux using the Fish shell

```sh
python -m venv .venv
chmod +x .venv/bin/activate.fish
source .venv/bin/activate.fish
pip install -r requirements.txt
```
