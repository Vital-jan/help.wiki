https://netcorecloud.com/tutorials/linux-send-mail-from-command-line-using-smtp-server/

sudo apt-get install ssmtp

 /etc/ssmtp/ssmtp.conf:

FromLineOverride=YES
mailhub=smtp.gmail.com:587
useSTARTTLS=YES
AuthUser=vitaljan.spam@gmail.com
AuthPass={password}

 test: sudo ssmtp -vvv revceivers-email@gmail.com

 php:
echo mail("vitaljan@gmail.com", "Test email", "Text email \n text2", "From: Vitaljan <vitaljan.spam@gmail.com>");