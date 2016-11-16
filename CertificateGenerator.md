##Summary
This API (crypt.api.certificate.CertificateGenerator) is use to create certificate easly from a configuration file located in the working directory. There is a default configuration file create if there is not one already :

    # This configuration file contains values for the certificate
    # used by this application. The certificate will be stored in
    # keystore.jks .
    
    kspassword=123456        #Password for the keystore.
    ksalias=SXP              #Alias for the certificate in the keystore.
    serialnumber=0123456789  #Serial Number.
    signalgorithm=MD5WithRSA #Algorithm used for siging the certificate. (SHA256withRSA)
    domainname=localhost     #IP / domain name of the serveur.

## Usage

Here is an exemple of use :
    
    //Create an instance which will use the given configuration file.
    CertificateGEnerator cert_gen = X509V3Generator.getInstance("certConfig.conf")

    //Create a new certificate with new keypair.
    cert_gen.CreateCertificate();

    //Store the new certificate in the given keystore file.
    cert_gen.StoreInKeystore("keystore.jks");
    