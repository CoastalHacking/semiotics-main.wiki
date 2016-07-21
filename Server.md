# Semiotics Server

The server component of Semiotics uses [EMFStore][0] by EclipseSource to persist [EMF models][2]. The server itself is a packaged version of EMFStore containing the Semiotics models, so most-if-not-all of its configuration is via EMFStore's configuration.

Note: EMFStore has not been reviewed by Coastal Hacking for security issues. It runs an XML-RPC web service and presumably deserializes Java objects :)

## Download and Installation

The server supports 64-bit Linux, Mac, and Windows via bundled versions of Eclipse. (Details about Eclipse product bundling [here][3].) Releases are available via this repository's [releases][1] page. Download one of the `server` ZIPs (e.g. `server-macosx.cocoa.x86_64.zip`).

### Linux

### Mac

The downloaded ZIP contains `Eclipse.app`. Unzip this to a directory of your choice (via command line):

    unzip ~/Downloads/server-macosx.cocoa.x86_64.zip -d ~/bin/semiotics/server

### Windows

## Configuration

### Data Directory

(See [[this wiki section|Server#eclipseini]] for notes on editing `eclipse.ini`.)

When persisting data, EMFStore server uses a default path of `$EMFSTORE_HOME/server/profiles/$EMFSTORE_PROFILE`, where:
* `$EMFSTORE_HOME` defaults to `HOME/.emfstore`
* `$EMFSTORE_PROFILE` defaults to `default`

#### EMFSTORE_HOME

To modify `$EMFSTORE_HOME`, edit `eclipse.ini` and add the `EMFStoreHome` program argument:

Before:

```ini
-startup
../Eclipse/plugins/org.eclipse.equinox.launcher_1.3.100.v20150511-1540.jar
--launcher.library
...
```

After:

```ini
-startup
../Eclipse/plugins/org.eclipse.equinox.launcher_1.3.100.v20150511-1540.jar
-EMFStoreHome=/path/to/secure/storage/client/semiotics
--launcher.library
...
```

#### EMFSTORE_PROFILE

To modify `$EMFSTORE_PROFILE`, edit `eclipse.ini` and add the `profile` program argument:

Before:

```ini
-startup
../Eclipse/plugins/org.eclipse.equinox.launcher_1.3.100.v20150511-1540.jar
--launcher.library
...
```

After:

```ini
-startup
../Eclipse/plugins/org.eclipse.equinox.launcher_1.3.100.v20150511-1540.jar
-profile=test
--launcher.library
...
```

### Superuser

es.properties Settings:
 emfstore.accesscontrol.authentication.superuser

### XML-RPC Port

es.properties Settings:
 emfstore.connection.xmlrpc.port

### Keystore

EMFStore uses a well-known private key by default. To use a different private (and public) key, perform the following steps:

* Generate a new keystore

`keytool -genkey -keyalg RSA -keystore emfstoreServer.keystore -alias semioticsServer`



es.properties Settings:
 emfstore.keystore.alias
 emfstore.keystore.password

## Starting and Stopping

### Mac

Start:

    open ~/bin/semiotics/server/Eclipse.app

Stop:

```bash
# Get PID
EMFS_PID=$(ps ax | awk '/bin\/semiotics\/server\/Eclipse\.app/{print $1}')

# kill
test ! -z "${EMFS_PID}" && kill ${EMFS_PID}
```

# Appendix

## Files

### eclipse.ini

The `eclipse.ini` file contains configurations passed to EMFStore when it starts.

Example:

```ini
-startup
../Eclipse/plugins/org.eclipse.equinox.launcher_1.3.100.v20150511-1540.jar
--launcher.library
../Eclipse/plugins/org.eclipse.equinox.launcher.cocoa.macosx.x86_64_1.1.300.v20150602-1417
-vmargs
-XstartOnFirstThread
-Dorg.eclipse.swt.internal.carbon.smallFonts
```

#### Linux

#### Mac

To access `eclipse.ini`:
* Right click on the `Eclipse.app` file and select `Show Package Contents`
* Navigate to `Contents` &rarr; `Eclipse` and double-click on `eclipse.ini`

#### Windows


[0]: http://www.eclipse.org/emfstore/
[1]: https://github.com/CoastalHacking/semiotics-main/releases
[2]: https://eclipse.org/modeling/emf/
[3]: http://www.vogella.com/tutorials/EclipseProductDeployment/article.html
