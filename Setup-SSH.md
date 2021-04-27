1. Download the .PEM file
2. We need to convert the .PEM file to .Ppk so puTTY can SSH into the machine and authenticate. Open PuTTYGen on your computer
3. Load an existing public/private key pair -> import our .PEM
4. Change the keyphrase to towson
5. Click **Save Private Key**
6. Open regular PuTTY
7. Navigate to Connection -> SSH -> Auth -> Click browse -> Load the new .Ppk file
8. Now under Session, enter the public IP of the AWS instance and click open
9. Enter our passphrase and the username is **ubuntu**
10. Profit