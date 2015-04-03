# WIP: Apache mod_nss configuration for Caml Crush

### Dependencies
sudo apt-get install libapache2-mod-nss

### Initializing a NSS database
It is necessary to configure a security database for apache.
The NSS database files will be stored in **/etc/apache2/nss-ssl** :

    cd /etc/apache2
    mkdir nss-ssl
    cd nss-ssl
    umask 0077
    touch nss-passwd.txt
    umask 0
    chown www-data:www-data *.db
    chown www-data:www-data nss-passwd.txt

Initialize the NSS database (you will be prompted to enter a DB password):

    certutil -N -d /etc/apache2/nss-ssl

### Add a PKCS\#11 middleware to the database
Now to use credentials stored on a token we need to add it to the database

    modutil -add "<module_name>" -libfile /<path_to_pkcs11_module>/libfoo.so -dbdir /etc/apache2/nss-ssl

### Edit trust parameters
Since the database is empty, no trust is configured, it is therefore necessary to edit trust parameters to use our certificate on the token.

Before that, you need to identify your CA certificates:

    certutil -L -d /etc/apache2/nss-ssl -h all

You should be able to identify CA certificates, now for each of them edit their trust (see **certutil --help**)

    certutil -M -n <token_label>:<CA_nickname> -t "C,," -d /etc/apache2/nss-ssl

### Configure Apache to use mod\_nss

Enable apache support for mod\_nss:

    a2enmod mod_nss

Edit **/etc/apache2/mods-enabled/nss.conf** to make sure apache will listen for https:

    ...
    Listen 443

Edit apache2 SSL site configuration file:

    <IfModule mod_nss.c>
    <VirtualHost *:443>
    ...
    NSSEngine on
    NSSCertificateDatabase /etc/apache2/nss-ssl

    NSSProtocol TLSv1
    NSSCipherSuite +ecdh_ecdsa_aes_128_sha,+rsa_aes_128_sha,+rsa_aes_256_sha

    #This avoids being prompted for a PIN when starting apache
    NSSPassPhraseDialog file:/etc/apache2/nss-ssl/nss-passwd.txt

    NSSNickname <token_label>:<server_cert_nickname>
    ...

If you use **NSSPassPhraseDialog** then edit **nss-passwd.txt** such as

    internal:<password for internal DB>
    <token_label>:<PIN for the PKCS#11 resource>

### Start Apache

Stop/start the daemon and check error logs.

    apache2ctl stop
    apache2ctl start