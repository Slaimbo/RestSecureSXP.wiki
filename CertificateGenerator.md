##Summary
This API (crypt.api.certificate.CertificateGenerator) is use to create certificate easly from a configuration file located in the working directory. There is a default configuration file created if there is not one already :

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

    //Create a new certificate with new keypair.
    cert_gen.CreateCertificate();

    //Store the new certificate in the given keystore file.
    cert_gen.StoreInKeystore("keystore.jks");

### Different Usefull Methodes

    
    //Get the keyPair object used for the certificate.
    KeyPair keypair = cert_gen.getKeysPair();

    //Get the Keystore password (Used in the creation of Jetty connectors)
    String ks_password = cert_gen.getKsPassword();

    //Set manualy the configuration file.
    cert_gen.setConfigFile("file.conf");

    //Initalization of data from file (must be used befor any creation).
    cert_gen.initDatas();

    //Create the certificate and keys for it. Return the new certificate.
    //if an certificate ha already been created, it will return and not create
    //a new one.
    Certificate cert = cert_gen.CreateCertificate();

Create a certificate chain of one certificate.
public Certificate[] CreateChainCertificate() throws Exception;

	/**
	 * Store the created certificate in the specified file (keystore).
	 * @param file_name The keystore file.
	 * #Author Pelletier Sébastien
	 */
	public void StoreInKeystore(String file_name) throws Exception;
    