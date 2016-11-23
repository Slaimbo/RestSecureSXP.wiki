#General
In order to make the communication between the frontend and the backend secure we used the ability of Jetty to enable HTTPS connection.

##New Method

A new method was created in order to handle easly the differents connector for the jetty serveur.
The given protocol can be "https", "http"to use secure, unsecure communication or both.                                   
`public void createAndSetConnector(int port, String protocol)`

##Implemented Usage
This is code can be found in rest.impl.JettyRestServer. It's the "start" method.
More detail on the certificate generation [[here|CertificateGenerator]].

    //Create the Jetty server.
    server = new Server();

    //Create the certificate and keystore that will be used for
    //the HTTPS connection.
    this.cert_gen = X509V3Generator.getInstance("certConfig.conf");
    this.cert_gen.CreateCertificate("self-signed");

    //if you need to print the certificate.
    //System.out.println("ici : " + this.cert_gen.CreateChainCertificate()[0] );
    this.cert_gen.StoreInKeystore("keystore.jks");
		
    //Create and set the HTTPS connector to Jetty.
    createAndSetConnector(port, "https");
    server.setHandler(context);

    server.start();
    server.join();

##Choosing signing process
You can choose between "self-sign" and "CA-sign" before launching the jetty server : 
`String signe_type = "self-signed";` You just need to modify `signe_type` from the start method.


