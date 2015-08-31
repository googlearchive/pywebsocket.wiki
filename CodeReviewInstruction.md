# Create and send a pull request #

pywebsocket uses pull requests for reviewing.

1. Fork pywebsocket, create a branch, commit modifications, and create/send a pull request. For how to create and send pull requests, see for example [Using pull requests](https://help.github.com/articles/using-pull-requests/).
2. Get an LGTM from the collaborators of pywebsocket.
3. The collaborators of pywebsocket merge the pull request.

# Run all unit tests #

cd to the root directory of the repository, and run
```
$ python test/run_all.py --log_level debug -- -v
```

# Check coding style #

Run [pep8](https://pypi.python.org/pypi/pep8)
```
$ pep8 --repeat **/*.py
```

# Release #

Update version in setup.py, and commit.

[Create a release](https://help.github.com/articles/creating-releases/).

Announce on the pywebsocket group.

# Update DEPS in Chromium #

Update the revision number part in the rule for pywebsocket

# Update pywebsocket copy in the WebKit repository #

http://trac.webkit.org/wiki/pywebsocket%3A%20a%20WebSocket%20server%20for%20layout%20tests