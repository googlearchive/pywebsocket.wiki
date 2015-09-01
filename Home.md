
# pywebsocket #

## What is it? ##

The pywebsocket project aims to provide a [WebSocket](https://tools.ietf.org/html/rfc6455) standalone server and a WebSocket extension for [Apache HTTP Server](https://httpd.apache.org/), mod\_pywebsocket.

pywebsocket is intended for **testing** or **experimental** purposes. To run with Apache HTTP Server, [mod\_python](http://www.modpython.org/) is required. For wss, mod\_ssl is also required.

pywebsocket supports RFC 6455 (and [some legacy protocols](WebSocketProtocolSpec.md)) and the following extension.

  * [WebSocket Per-message Compression (permessage-deflate)](https://tools.ietf.org/html/draft-ietf-hybi-permessage-compression-17)

## How can I use it? ##

To try mod\_pywebsocket, please do:
```
git clone https://github.com/google/pywebsocket.git
```
and follow the instructions in [README](../blob/master/README).

To run mod\_pywebsocket as an Apache HTTP Server extension module, please read comments in
[mod\_pywebsocket/\_\_init\_\_.py](../blob/master/mod_pywebsocket/__init__.py).

To run mod\_pywebsocket as a standalone server (i.e., not using Apache HTTP Server), please
read comments in
[mod\_pywebsocket/standalone.py](../blob/master/mod_pywebsocket/standalone.py).

See [TestingYourWebSocketImplementation](TestingYourWebSocketImplementation) for quick tutorial for testing your WebSocket implementation using pywebsocket.

## Examples ##

The following is a list of **third party** examples.

  * https://code.google.com/p/websocket-sample/

## Questions or suggestions? ##

We have a list for users and developers. Please join https://groups.google.com/group/pywebsocket.

## For developers who intend to contribute to pywebsocket ##

### Legal ###

You must complete the [Individual Contributor License Agreement](https://cla.developers.google.com/about/google-individual). You can do this online, and it only takes a minute. If you are contributing on behalf of a corporation, you must fill out the [Corporate Contributor License Agreement](https://cla.developers.google.com/about/google-corporate) and send it to us as described on that page.

### Nuts and bolts ###

Basically, we apply [PEP-8 coding style guide](https://www.python.org/dev/peps/pep-0008/) to Python code in this project and in some case we follow some rules from [Google Python style guide](https://google-styleguide.googlecode.com/svn/trunk/pyguide.html) if they don't conflict with PEP-8.

We use pull requests for reviewing code. Please send a pull request and get lgtm. See [CodeReviewInstruction](CodeReviewInstruction) for more details.

See also [WebSocketProtocolSpec](WebSocketProtocolSpec), a note for developer about WebSocket protocol design.

### Watching reviews and bugs ###

[Watch pywebsocket repository on GitHub](https://help.github.com/articles/watching-repositories/) to watch reviews and bug issues.

OBSOLETE: [pywebsocket-reviews](https://groups.google.com/group/pywebsocket-reviews) and [pywebsocket-bugs](https://groups.google.com/group/pywebsocket-bugs) are no longer used after pywebsocket is migrated to GitHub in August 2015.