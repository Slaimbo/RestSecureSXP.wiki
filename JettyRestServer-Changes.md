#General
In order to make the communication between the frontend and the backend secure we used the ability of Jetty to enable HTTPS connection.

##New Methods

    //Create and link the proper connector to
    //the jetty serveur. protocol can be "https" or "http"
    //to use secure or not secure communication.
    //createAndSetConnector(int port, String protocol);
    createAndSetConnector(8081, "https");

##Implemented Usage
This is code can be found in rest.impl.JettyRestServer. It's the "start" method.
More detail on the certificate generation More details on this [[my internal link|internal-ref]]

    //Create the Jetty server.
    server = new Server();

    //Create the certificate and keystore that will be used for
    //the HTTPS connection.
    this.cert_gen = X509V3Generator.getInstance("certConfig.conf");
    this.cert_gen.CreateCertificate();
    //if you want to print the certificate.
    //System.out.println("ici : " + this.cert_gen.CreateChainCertificate()[0] );
    this.cert_gen.StoreInKeystore("keystore.jks");
		
    createAndSetConnector(port, "https");
    server.setHandler(context);

    server.start();
    server.join();
