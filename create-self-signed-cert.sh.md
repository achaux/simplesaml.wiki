#!/bin/sh
    
    # Generate a self-signed SSL certificate for local development
    # Make sure the directories specified for $SERVER_CERTS_BASE_DIR exist.
    # You may need to modify directory locations based on your webserver setup.
    
    HOST_NAME=idp.educause.edu
    SERVER_CERTS_BASE_DIR=/etc/pki/tls
    
    # Display instructions to user:
    
    echo
    echo
    echo "#########################################################################################"
    echo "#                    PLEASE READ THE FOLLOWING INSTRUCTIONS                             #"
    echo "#########################################################################################"
    echo
    echo "type 'none' when asked to 'Enter pass phrase for $HOST_NAME.orig.key'"
    echo "type 'none' when asked 'Verifying - Enter pass phrase for $HOST_NAME.orig.key'"
    echo "type 'none' when asked 'Enter pass phrase for $HOST_NAME.orig.key'"
    echo
    echo "type 'US' when asked 'Country Name (2 letter code) [AU]:'"
    echo "type 'CO' when asked 'State or Province Name (full name) [Some-State]:'"
    echo "type 'BOULDER' when asked 'Locality Name (eg, city) []:'"
    echo "type 'EDUCAUSE' when asked 'Organization Name (eg, company) [Internet Widgits Pty Ltd]:'"
    echo "type '$HOST_NAME' when asked 'Organizational Unit Name (eg, section) []:'"
    echo "type '$HOST_NAME' when asked 'Common Name (e.g. server FQDN or YOUR name) []:'"
    echo "type your email address when asked 'Email Address []:'"
    echo
    echo "Leave blank (hit enter) when ased for 'A challenge password []:'"
    echo "Leave blank (hit enter) when ased for 'An optional company name []:'"
    echo
    
    # 1) Generate a private key with a password
    openssl genrsa -des3 -out $HOST_NAME.orig.key 2048
    
    # 2) Remove the pass phrase of the RSA private key, 
    # otherwise you will have to enter pass phrase every time you start apache
    openssl rsa -in $HOST_NAME.orig.key -out $HOST_NAME.key
    
    # 3) Generate certificate signing request
    openssl req -new -key $HOST_NAME.key -out $HOST_NAME.csr
    
    # 4) Generate the SSL certificate
    openssl x509 -req -days 9999 -in $HOST_NAME.csr -signkey $HOST_NAME.key -out $HOST_NAME.crt
    
    # 5) Move files into place
    if [ ! -d "$SERVER_CERTS_BASE_DIR/certs" ]
    then
      mkdir $SERVER_CERTS_BASE_DIR/ssl.crt;
    fi
    if [ ! -d "$SERVER_CERTS_BASE_DIR/private" ]
    then
      mkdir $SERVER_CERTS_BASE_DIR/ssl.csr;
    fi
    #mv -f $HOST_NAME.crt $SERVER_CERTS_BASE_DIR/certs/$HOST_NAME.crt
    #mv -f $HOST_NAME.csr $SERVER_CERTS_BASE_DIR/private/$HOST_NAME.csr
    #mv -f $HOST_NAME.key $SERVER_CERTS_BASE_DIR/ssl.key/$HOST_NAME.key
    mv -f $HOST_NAME.crt $SERVER_CERTS_BASE_DIR/certs/localhost.crt
    mv -f $HOST_NAME.csr $SERVER_CERTS_BASE_DIR/private/$HOST_NAME.csr
    mv -f $HOST_NAME.key $SERVER_CERTS_BASE_DIR/private/localhost.key
    
    #6 ) Clean up
    rm ./$HOST_NAME.orig.key
