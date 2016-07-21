# Semiotics Server

The server component of Semiotics uses [EMFStore][0] by EclipseSource to persist [EMF models][2]. The server itself is a packaged version of EMFStore containing the Semiotics models, so most-if-not-all of its configuration is via EMFStore's configuration.

Note: EMFStore has not been reviewed by Coastal Hacking for security issues. It runs an XML-RPC web service and presumably deserializes Java objects :)

## Installation

The server supports 64-bit Linux, Mac, and Windows via bundled versions of Eclipse (details about this [here][3]). Releases are available via this repository's [releases][1] page. Download one of the `server` ZIPs (e.g. `server-macosx.cocoa.x86_64.zip`).

### Linux

TODO

### Mac

Extract `Eclipse.app` to a directory of your choice:

    unzip ~/Downloads/server-macosx.cocoa.x86_64.zip -d /path/to/some/directory

### Windows

TODO

## Certificate Setup

TODO

## Configuration

### Home Directory and Profile Name

### Superuser

### XML-RPC Port

### Keystore

# Appendix

## Files

### eclipse.ini

#### Linux

#### Mac

#### Windows


[0]: http://www.eclipse.org/emfstore/
[1]: https://github.com/CoastalHacking/semiotics-main/releases
[2]: https://eclipse.org/modeling/emf/
[3]: http://www.vogella.com/tutorials/EclipseProductDeployment/article.html
