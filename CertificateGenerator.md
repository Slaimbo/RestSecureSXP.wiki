##Summary
This API (crypt.api.certificate.CertificateGenerator) is used to create certificate easily from a configuration file located in the working directory. There is a default configuration file created if no file is found :

    # This configuration file contains values for the certificate
    # used by this application. The certificate will be stored in
    # keystore.jks .
    
    kspassword=123456        #Password for the keystore.
    ksalias=SXP              #Alias for the certificate in the keystore.
    serialnumber=0123456789  #Serial Number.
    signalgorithm=MD5WithRSA #Algorithm used for siging the certificate. (SHA256withRSA)
    domainname=localhost     #IP / domain name of the serveur.

**Note that ONE CertificateGenerator can only generate ONE certificate.**

## Usage

Here is an exemple of use :
    
    //Create an instance which will use the given configuration file.
    CertificateGEnerator cert_gen = X509V3Generator.getInstance("certConfig.conf")

    //Create a new self-signed certificate with new keypair and return it.
    cert_gen.CreateCertificate("self-signed");

    //Store the new certificate in the given keystore file.
    //(It will use password from the configuration file.)
    cert_gen.StoreInKeystore("keystore.jks");

### Different Usefull Methods

    
Get the keyPair object used for the certificate.

    KeyPair keypair = cert_gen.getKeysPair();

Get the Keystore password (Used in the creation of Jetty connectors)

    String ks_password = cert_gen.getKsPassword();

Set manually the configuration file path.

    cert_gen.setConfigFile("file.conf");

Initialization of data from file (must be used before any creation).

    cert_gen.initDatas();

Create the certificate and keys for it. Return the new certificate. If a certificate has already been created, it will return it but not create a new one. Replace type by the wanted singing process among "self-signed" or "CA-signed" which will self sign or CA sign the certificate.

    Certificate cert = cert_gen.CreateCertificate(type);

Create a certificate chain with one certificate. Generating one before if CreateCertificate() has never been called.

    Certificate[] cert_chain = cert_gen.CreateChainCertificate();

Store the created certificate in the specified file (keystore.jks by default).

    cert_gen.StoreInKeystore("keystore.jsk");
    

### What's keystore?  


A keystore is a file where we save pair key and certificate with a password defined in the config file.  
We need this file to create https connector.  
When a browser connecting on server, we give him the auto-signed certificate.  