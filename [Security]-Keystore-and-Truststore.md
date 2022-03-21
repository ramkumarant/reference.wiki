### Create self-signed keystore with SAN certificate
```
keytool -keypasswd -alias "localhost" -keypass changeit -new changeit2 -keystore localhost.jks -storepass changeit
keytool -list -v -keystore localhost.jks -storepass changeit2
```


### Change keystore password
```
keytool -keypasswd -alias "localhost" -keypass changeit -new changeit2 -keystore localhost.jks -storepass changeit
keytool -list -v -keystore localhost.jks -storepass changeit2
```

### Change key password
```
keytool -storepasswd -new changeit2 -keystore localhost.jks -storepass changeit
keytool -list -v -keystore localhost.jks -storepass changeit2
```

### Convert JKS (.jks) keystore to PKCS12 (.p12 or .pxf) keystore
```
keytool -v -importkeystore -srckeystore localhost.jks -destkeystore localhost.pfx -srcstoretype JKS -deststoretype PKCS12 -srcstorepass changeit -deststorepass changeit
keytool -list -v -keystore localhost.pfx -storepass changeit
```

### Convert PKCS12 (.p12 or pxf) to JKS (.jks) keystore
```
keytool -v -importkeystore -srckeystore localhost.pfx -destkeystore localhost.jks -srcstoretype PKCS12 -deststoretype JKS -srcstorepass changeit -deststorepass changeit
keytool -list -v -keystore localhost.jks -storepass changeit
```
