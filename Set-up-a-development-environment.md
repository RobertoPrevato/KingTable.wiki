Please follow the instructions [about Gulp](https://github.com/RobertoPrevato/KingTable/tree/master/source/gulp)
and the instructions for provided [Flask development server](https://github.com/RobertoPrevato/KingTable/tree/master/servers/flask).

---
Prepare the `httpdocs` folder by issuing the command:
```bash
gulp dev-init
```

Run unit tests continuously by issuing the command:
```bash
gulp watch-unit
```

Run the provided Flask server (it will serve static files from `httpdocs` folder).

Where 'env' is the name of Python virtual environment:
```bash
# Unix:
env/bin/python server.py

# Windows
env\Scripts\python server.py
```