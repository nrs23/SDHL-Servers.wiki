# HTTPS cert renewal

Copied verbatim from Simon's emails.  

First email:  

> Hi Nic,  
> 
> Just noting here how to renew HTTPS certs on SHL2:  
> 
> elevate to root  
>     sudo su  
> cd to home  
>     cd  
> enter the acme.sh dir  
>     cd acme.sh  
> list the certs being managed and determine the cert to be renewed  
>     ./acme.sh &#x2013;list  
> stop the webserver  
>     systemctl stop nginx  
> renew the cert  
>     ./acme.sh &#x2013;renew -d [domain name]  
> wait for success  
> start the webserver  
>     systemctl start nginx  
> 
> This process is not ideal since it requires the webserver to go down - it could potentially be automated to run at midnight or such but that could run into trouble if the webserver doesn't come back up for some reason.  
> 
> Ideally, we would use certbot which can use its nginx plugin which can update certs without taking the server down. However, that isn't working:  

```
    [root@shl2 sw206]# certbot
    Saving debug log to /var/log/letsencrypt/letsencrypt.log
    Plugins selected: Authenticator nginx, Installer nginx
    Starting new HTTPS connection (1): acme-v02.api.letsencrypt.org
    
    Which names would you like to activate HTTPS for?
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    1: shl2.inf.sussex.ac.uk
    2: balder.inf.susx.ac.uk
    3: bragi.inf.susx.ac.uk
    4: eir.inf.susx.ac.uk
    5: foresti.inf.susx.ac.uk
    6: freyja.inf.susx.ac.uk
    7: freyr.inf.susx.ac.uk
    8: frigga.inf.susx.ac.uk
    9: kvasir.inf.susx.ac.uk
    10: loki.inf.susx.ac.uk
    11: njord.inf.susx.ac.uk
    12: odin.inf.susx.ac.uk
    13: skadi.inf.susx.ac.uk
    14: vor.inf.susx.ac.uk
    15: preservingcommunityarchives.co.uk
    16: queerheritagesouth.co.uk
    17: www.queerheritagesouth.co.uk
    18: reanimatingdata.co.uk
    19: archives.reanimatingdata.co.uk
    20: fact.network
    21: ifte.network
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Select the appropriate numbers separated by commas and/or spaces, or leave input
    blank to select all options shown (Enter 'c' to cancel): 20
    Requesting a certificate for fact.network
    Performing the following challenges:
    http-01 challenge for fact.network
    Waiting for verification...
    Challenge failed for domain fact.network
    http-01 challenge for fact.network
    Cleaning up challenges
    Some challenges have failed.
    
    IMPORTANT NOTES:
     - The following errors were reported by the server:
    
       Domain: fact.network
       Type:   connection
       Detail: 139.184.48.71: Fetching
       http://fact.network/.well-known/acme-challenge/K-7A-FmQaVT-N6MAwuv8Kvv3XXy-B2FedbuJZKe1PPc:
       Connection reset by peer
    
       To fix these errors, please make sure that your domain name was
       entered correctly and the DNS A/AAAA record(s) for that domain
       contain(s) the right IP address. Additionally, please check that
       your computer has a publicly routable IP address and that no
       firewalls are preventing the server from communicating with the
       client. If you're using the webroot plugin, you should also verify
       that you are serving files from the webroot path you provided.
```

> I don't know why this doesn't work..  "Connection reset by peer" could imply the request is being cancelled by a network filter or firewall? But the acme.sh uses the same protocol (I think) and works&#x2026; You may have to take this up with ITS (Sorry!)  
> Of course let me know of any questions or if I can assist further.  
> 
> Best,  
> 
> Simon  

Second email:  

> OK, apologies, the previous is not entirely correct.  
> 
> I believe ITS are blocking letsencrypt requests / acme protocol. The reason acme.sh work is that it's using different validation methods to certbot  

```
    [root@shl2 acme.sh]# ./acme.sh --list
    Main_Domain                        KeyLength  SAN_Domains  CA               Created               Renew
    archives.reanimatingdata.co.uk     "2048"     no           LetsEncrypt.org  2023-09-18T16:36:14Z  2023-11-16T16:36:14Z
    fact.network                       "2048"     no           ZeroSSL.com      2023-09-22T12:43:25Z  2023-11-20T12:43:25Z
    ifte.network                       "2048"     no           ZeroSSL.com      2023-09-19T16:05:17Z  2023-11-17T16:05:17Z
    preservingcommunityarchives.co.uk  "2048"     no           ZeroSSL.com      2023-09-18T16:38:07Z  2023-11-16T16:38:07Z
    queerheritagesouth.co.uk           "2048"     no           LetsEncrypt.org  2023-09-21T15:37:36Z  2023-11-19T15:37:36Z
    reanimatingdata.co.uk              "2048"     no           ZeroSSL.com      2023-09-18T16:37:06Z  2023-11-16T16:37:06Z
    www.queerheritagesouth.co.uk       "2048"     no           LetsEncrypt.org  2023-09-21T15:37:51Z  2023-11-19T15:37:51Z
```

> The ZerroSSL.com ones are using DNS validation using cloud flare - acme.sh uses the cloudflare API to insert a validation record. Or it's using ALNP which enables letsencrypt to validate over port 443 only (rather than the default port 80 which is what I suspect ITS are blocking)  
> 
> Certbot don't support either of those methods out of the box (looks like there's a script to enable DNS). But the good news is the the ZeroSSL.com ones (DNS validation) don't require the webserver to go down.  
> 
> <https://dash.cloudflare.com/>  
> 
> User: simon.wibberley@sussex.ac.uk  
> Pass: I'll send separately  
> 
> Apologies for how needlessly complex this is! Again, more than happy to provide support / advice going forward.  
> 
> Best,  
> 
> Simon  
