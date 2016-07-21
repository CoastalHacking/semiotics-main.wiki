# Semiotics Server

The server component of Semiotics uses [EMFStore][0] by EclipseSource to persist [EMF models][2]. The server itself is a packaged version of EMFStore containing the Semiotics models, so most-if-not-all of its configuration is via EMFStore's configuration.

Note: EMFStore has not been reviewed by Coastal Hacking for security issues. It runs an XML-RPC web service and RIM, so yeah mitigate the risk :)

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

(Refer to the [[Data Directory|Server#data-directory]] section for information on the server's default data directory and how to change it.)

EMFStore uses the default user name of `super` with a password of `super`. ([Issue #5][4] tracks not having a default password.) To change the password, edit `$DATA_DIRECTORY/conf/es.properties` and update the `emfstore.accesscontrol.authentication.superuser.password` property. To change the username, change the `emfstore.accesscontrol.authentication.superuser` property.

Example:

```ini
#
# Authentication
#

# Defines the name of the super user. The super user will be created on server startup if not present.
# If the super user is deleted while runtime, you have to restart the server in order to restore it.
# Options: Any name
# Default: "super"
#
emfstore.accesscontrol.authentication.superuser = admin

# The password for the super user account.
# Options: Any password
# Default: "super"
#
emfstore.accesscontrol.authentication.superuser.password = ,4FxaHcmwefCqtTq7X;LAoqgPekojHcVhKLNEPd
```

### XML-RPC Port

(Refer to the [[Data Directory|Server#data-directory]] section for information on the server's default data directory and how to change it.)

EMFStore uses a default port of `8080` for its XML-RPC service. To change this, edit  `$DATA_DIRECTORY/conf/es.properties` and update the `emfstore.connection.xmlrpc.port` property.

Example:

```ini
# Defines the Port for the XML RPC server. Normally we want to use the "442" HTTPS port. However, on 
# Linux/Unix based systems lower ports (<1024) are restricted. One workaround for these operating systems is to 
# listen on higher port and to setup a port forward from 443 to the specified port.
# Options: Any possible port
# Default: [RV] "443", [DV] "8080"
#
emfstore.connection.xmlrpc.port= 5443
```

### Keystore

By default, EMFStore uses a well-known private key protected by the password of `123456`. To use a different private (and public) key and password, generate a new keystore. (Refer to the [[Data Directory|Server#data-directory]] section for information on the server's default data directory and how to change it.)

```bash
rm $DATA_DIRECTORY/emfstoreServer.keystore
keytool -genkey -keyalg RSA -keystore $DATA_DIRECTORY/emfstoreServer.keystore -alias semiotics
```

Modify `$DATA_DIRECTORY/conf/es.properties` and update the following properties:
* `emfstore.keystore.alias`
* `emfstore.keystore.password`

Example:

```ini
...
# Defines the alias of the main server certificate stored in the keystore.
# Options: any alias allowed in the keystore
# Default: dependent of the used certificate
#
emfstore.keystore.alias = semiotics

# Password for the selected certificate.
# Options: any password
# Default: dependent of the used certificate
#
emfstore.keystore.password = BDMw7n<GpMGtQU4Z#ogFQDATGuRFAGpYyUyRoez
...
```

Finally, export the public key so it can be imported into the Semiotics clients:

```shell
keytool -export -rfc -keystore $DATA_DIRECTORY/emfstoreServer.keystore -alias semiotics -file $DATA_DIRECTORY/emfstoreServer.public-key
Enter keystore password:
Certificate stored in file <[...]/emfstoreServer.public-key>
```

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
[4]: https://github.com/CoastalHacking/semiotics-main/issues/5