This is how to self-sign a Java application container file (JAR) with command line tools available in unix-based operating systems such as Mac OS X and GNU Linux.

## Creating the key

`keytool -genkey -keystore mykeystore -alias myalias`

## Creating the certificate 

`keytool -selfcert -keystore mykeystore -alias myalias`

## Signing the JAR file

`jarsigner -keystore mykeystore CodeRhino.jar myalias`