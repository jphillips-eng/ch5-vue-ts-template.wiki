# Overview
Progressive web apps are HTML5 apps that can be "installed" on devices from browsers onto PC/Mac/iOS/Android devices. Browsers enforce strict security requirements for this to be possible - so the server must serve the project via HTTPS and the server certificate must be signed by a CA that is trusted by the client device. Typically, a certificate chain will be created and managed by the client IT department, however for development & testing purposes it is still necessary to have a certificate chain to test that PWA functionality works as expected. This doc will describe how to create a certificate chain using a software called [XCA](https://hohnstaedt.de/xca/) and installing the certificates onto a 3/4-series processor.

## Create a certificate database using XCA
With XCA installed open it up and at the top-left click "File" > "New Database". Choose a location to save the database and give it a name and a password.

## Create the root certificate (CA)
With the database created we will now create the root CA certificate that will be responsible for signing other certificates to establish a chain of trust. Navigate to the "Certificates" tab and click "New Certificate" to the right to open up the certificate creation page. At the bottom of the page set the "Template for the new certificate" to "[default] CA" then hit "Apply All".

Move on to the Subject tab at the top of the page and give the certificate an internal name. This name can be anything and is not tied to the certificate itself, it's just so you can identify this certificate in XCA.

Now we need to set the "Distinguished Name" for the certificate by providing the following information:
1. Set the "countryName" to a [two-letter country code](https://www.nationsonline.org/oneworld/country_code_list.htm). For example "US", "GB", "FR", etc. 
2. Set the "stateOrProvinceName" to a state/province. For example "New Jersey"
3. Set the "localityName" to a city/town/district/etc. For example "Rockleigh"
4. Set the "organizationName" to the name of the organization that manages this certificate chain.
5. Set the "orgnizationalUnitName" to the name of the department/team/etc that manages the certificate chain in the organization. This can be anything, for example "IT" or "Development".
6. Set the "commonName" of the certificate. This name can be anything when it comes to any CA, for example "My Root CA".
7. Set the "emailAddress" to the address of whatever department/organization/person manages the certificate chain.

With that information filled out we now need to create a "Private Key" for the certificate. The CA certificate will use this key to sign other certificates. The Private Key is one of the core components for establishing a chain-of-trust for certificates. At the bottom of the page click "Generate a new key" and give it a name. The name can be anything, for example "My Root CA key". Set the "Keytype" to "RSA". Set the "Keysize" to "4096 bit" if the processor is a 4-series, or "2048 bit" if 3-series. 

The subject page should now look something like this:

![create_ca_1](https://github.com/jphillipsCrestron/ch5-react-ts-template/assets/103788511/627940be-c7df-4f93-8f23-d206a00a5189)

Now move on to the Key Usage tab at the top and under the "X509v3 Key Usage" section at the left click the "Critical" check box. Now hit "OK" at the bottom right of the page to create the certificate. Now the "Certificates" tab in XCA will list the certificate we just created.

We will need to export the root as both a .pem (cert + key) and .pfx (password protected cert + key). To do so, right click on the root in the Certificates tab in XCA and click "Export" > "File". Change the "Export Format" to "PEM + key (.pem)" and change the "Filename" to "rootCA_cert.cer" and export it. Export the root again, this time set the "Export Format" to "PKCS #12 (.pfx)". You can use the .pfx to add to your Windows certificate store or MacOS Keychain.

## Create an intermediate certificate
An intermediate certificate is the same thing as the root certificate - in that it signs other certificates - however it does not sign itself, instead it is signed by either another intermediate higher in the chain or the root itself. Creating an intermediate is generally not required, however it is recommended as a best practice for certificates. However, it is possible in the future browsers will not trust certificates that are signed directly by the root, and instead may require certificates be signed by an intermediate.

To create the intermediate, follow the same steps from the above "Create the root certificate (CA)" section - with the only difference being that in the Source tab set the "Signing" to "Use this Certificate for signing" and choose the root that was previously created and choosing a different common/internal name in the Subject tab, as well as creating its own private key (important!). When you finish and go to click "OK" it may state that there is a date/time mismatch. If so, select "Adjust date and continue".

We will need to export the intermediate as both a .pem (cert + key) and .pfx (password protected cert + key). To do so, right click on the intermediate in the Certificates tab in XCA and click "Export" > "File". Change the "Export Format" to "PEM + key (.pem)" and export it. Export the intermediate again, this time set the "Export Format" to "PKCS #12 (.pfx)". You can use the .pfx to add to your Windows certificate store or MacOS Keychain.

## Generate a Certificate Signing Request (CSR)

Before we move on to creating the server certificate we will generate a CSR from the processor that we can add into XCA and sign with the intermediate (if available) or root (if no intermediate).

Connect to the processor via SSH (can use Toolbox Text Console, PuTTY, MobaXTerm, any SSH terminal) and run the "createcsr" command, which has the following syntax:

```
CREATECSR C:ST:L:O:OU:CN:E [-I:<option>] [-S:<altname>[,<altname>],...]
        where C = 2 letter country code
        where ST = Full state or province name
        where L = Locality or city name
        where O = Organization or company name
        where OU= Organizational Unit name or division
        where CN = site name or domain name
        where E = Email address
        where -I: Ignore blank parameters
          <option> is 'true' or 'false'
        where -S: Subject Alternative Name parameter(s)
          <altname> is a type:value; valid types are 'DNS', 'IP', 'email', 'URI'
        Values that contain spaces must be enclosed in quotes.`
```

Example usage:

createcsr US:"New Jersey":Rockleigh:"My Organization":"My Department":processorhostname.processordomainname:myemail@provider.com -S:DNS:processorhostname.processordomainname,IP:192.168.1.100

Notice those details are the subject details for the certificate, similar to what we did with the intermediate/root. Except this time the common name is the hostmain.domainname of the processor/server, or its IP address, and we also specify a subject alternative name (required by browsers) for this request which is just both the hostname.domainname and the IP.

Once the command is entered it will generate the CSR in an inaccessible location, move it to a publicly accessible location by running the command:

For 4-series: `move \sys\request.csr \user`

For 3-series: `move /sys/request.csr /user/request.csr`

Now the request.csr is in the user directory which can be accessed via FTP (using File Manager tool in Toolbox, FileZilla, MobaXTerm, etc). Download it to your machine then in XCA under the "Certificate signing requests" tab click "Import" and import the request.csr file.

## Create the server certificate
The server certificate is the certificate that the server/processor certificate will present in a web browser and the CH5 websocket connection (on port 49200).

To create the server certificate we will use the imported CSR from the previous step. In XCA under the "Certificate signing requests" tab right click the imported CSR and click "Sign". In the new window under the "Signing" section select "Use this certificate for signing" and select the intermediate (if created) or the root (if no intermediate). Set the "Template for the new certificate" to "[default] TLS_Server" then click "Apply All".

In the Extensions tab near the bottom remove everything in the "X509v3 Subject Alternative Name" field. Click "Edit" to the right. Click "Add" in the new window. Set the "Type" to "DNS" and for the "Content" put in the processor FQDN (hostname.domainname). Click "Add" again and set the "Type" to "IP", set the "Content" to the IP address of the processor (it is fine if this does not always match the actual IP, but if possible, try to do so). You can keep adding as many DNS and IP entries as you like if there are possibly other values this certificate could be served from, but you do need at least one listed here.

Click "OK" at the bottom to create the certificate.

We will need to export the certificate as a .pem (cert + key). To do so, right click on the newly signed certificate in the Certificates tab in XCA and click "Export" > "File". Change the "Export Format" to "PEM + key (.pem)", change the "Filename" to "srv_cert.cer" and export it.

## Loading the certificates to the processor

We need to load the root, any intermediates, and the server certificate to the processor. This can be done using any FTP software (File Manager in Toolbox, FileZilla, MobaXTerm, etc). Move the certificate files into the processor user folder (root should be named rootCA_cert.cer, server should be named srv_cert.cer, intermediates can be named anything).

Now use any SSH terminal (Text Console in Toolbox, PuTTY, MobaXTerm, etc) and run the following commands:

Add any intermediates to the intermediate cert store first (repeat for however many intermediates there are, skip if none):

`certificate addf <intermediate certificate file name> intermediate`

Move the root certificate into the sys directory:

4-series: `move \user\rootCA_cert.cer \sys`

3-series: `move /user/rootCA_cert.cer /sys/rootCA_cert.cer`

Move the server certificate into the sys directory:

4-series: `move \user\srv_cert.cer \sys`

3-series: `move /user/srv_cert.cer /sys/srv_cert.cer`

Set the processor to use the CA with the signed certificate:

`ssl ca`

Reboot the processor:

`reboot y`

The processor will now be using the certificate chain that has just been created. You will also need to add the root and intermediates to your Windows/MacOS/iOS/Android devices for them to ever trust the server certificate, and therefor allow the browser to run the application as a PWA.