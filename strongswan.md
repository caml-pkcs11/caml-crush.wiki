# strongswan configuration for Caml Crush

### Dependencies
This was tested on strongswan 5.2.0 but should work on earlier versions as well.

    sudo apt-get install libstrongswan-extra-plugins

### Strongswan PKCS#11 configuration

Edit the pkcs11 strongswan configuration **/etc/strongswan.d/charon/pkcs11.conf** :

    pkcs11 {

    # Whether to load the plugin. Can also be an integer to increase the
    # priority of this plugin.
    load = yes

    # Whether to load certificates from tokens.
    load_certs = yes
    ...
    # List of available PKCS#11 modules.
    modules {
        libp11client {
                path = /usr/local/lib/libp11client.so
        }
      }
    }

### Edit **ipsec.secrets** file to provide PIN and slot information:

    #Syntax is %smartcard<slot>:<keyid> "PIN"
    : PIN %smartcard0:123456 "whatever_the_pin_is"

### Sample host2host configuration

Here is the **ipsec.conf** file on the side which has Caml Crush installed:

```
...
conn %default
        ikelifetime=60m
        keylife=20m
        rekeymargin=3m
        keyingtries=1
        keyexchange=ikev1

conn host-host-con
        type=transport
        authby=pubkey
        left=192.168.39.54
        leftsubnet=192.168.39.54/32
        #leftcert is no present as it is derived from PKCS#11 lookups
        # and mapped to following leftid
        leftid="C=FR, ST=IDF, O=TestPKI, CN=PKCS11IPSec"
        leftfirewall=yes
        right=192.168.39.5
        rightsubnet=192.168.39.5/32
        rightid="C=FR, ST=IDF, O=TestPKI, CN=ClassicIPSec"
        #Sample suites, should be adapted to enforce modes!
        esp=aes256gcm128-sha256-modp2048
        ike=aes256gcm128-sha256-modp2048
        auto=add
```

The configuration has to be adapted on the other machine. Obviously, CA certificates must be installed in strongswan trust store (namely **/etc/ipsec.d/cacerts/**).

### Testing
Restart strongswan and try to establish a connection:

    ipsec restart
    ipsec listcerts
    ipsec rereadsecret
    ipsec up host-host-con


### Limitations
Please note that strongswan expects the RSA public key on the token (it cannot derive it from the certificate).
Furthermore, it is assumed that RSA public key and the associated certificate are `public` PKCS#11 objects, meaning stored with `CKA_PRIVATE` set to `FALSE`.

Caml Crush and strongswan have not yet been tested using ECC certificates and keys, this page should be updated when the test results are known.