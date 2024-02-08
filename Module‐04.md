# VeraCrypt (Free Disk Encryption)

[Download (Links to an external site.)](https://www.veracrypt.fr/en/Downloads.html)

 

[Beginner's Guide (Links to an external site.)](https://www.veracrypt.fr/en/Beginner%27s%20Tutorial.html)

 

[Documentation](https://www.veracrypt.fr/en/Documentation.html)

***

# Crypto Hands-on

## [Demo Video](https://champlain.instructuremedia.com/embed/ad85ca81-4c40-4613-ad98-f614226bed0e)

### In this hands-on activity I want you to have an idea of:

1. What is the content of an encrypted file.

2. How to use Public Key Cryptography (PKC) so you have an idea what is needed when you tackle something similar in an investigation.


For this activity, I want you to use Kleopatra, a part of GPG4Win tool.

It should be installed on the lab computers.

If you want to do the lab or use the software later, you can download the GPG4Win from here: [https://www.gpg4win.org/Links to an external site.](https://www.gpg4win.org/)


### Task #1: Generate a pair of keys for yourself and submit proof of that.

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/44846b4a-3925-4443-989d-0c216c5650c8)

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/31546999-77cd-48a9-941a-c0723b5030d2)



### Task #2: Exchange your public key with your partner and send an encrypted message to each other. You need to show proof of the message sent and the message received.

You first need to send your public key to a partner. Click to highlight your key in Kleopatra, then File and Export at the top right. You can use the class discussion forum or email/google drive to exchange keys and files. 

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/6f88e3c2-38d0-49a6-9958-af43e87cc024)

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/ae16cd32-af7e-4fa0-8310-45b2d4c18356)

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/020a4dfc-dfb9-407f-9482-fed6ef5e9a00)

Then you and your partner download and import each others keys. Double clicking the .pub key files from your partner should import the key into Kleopatra. 

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/da61ac8c-a31d-4863-ab68-b44d62807ebd)

After importing the partners key and certifying it, you can click to highlight and then select sign/encrypt to start encrypting a file for your partner.

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/e0fb3d69-c22e-4db1-a5a0-0a74ad60ebdf)
 

When encrypting be sure to uncheck encrypt for me and start typing the name of your partners imported key under encrypt for others.

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/48faf370-05ed-4fb1-83c0-ea46d8df24e5)

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/ae8c9e58-1c97-46ee-87dc-c65f72b18d41)

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/14186f80-ad34-463c-b5db-4f7a2e3e2f71)

After selecting sign/encrypt your encrypted file will be in the same location as your original but appended with .gpg at the end. Share your encrypted meme with your partner and they should be able to double-click it to decrypt it if they imported your public key. 


### Please submit screenshots showing your keys and decrypted meme files

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/3533934f-367a-438a-961d-0fd07971dc37)

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/d75caa96-03b5-4adf-bb62-bef7000b41bb)

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/54b8b93f-c237-477e-8b03-ec4a1bc8ea8e)

![image](https://github.com/LPouliot/Sophomore-Spring-FOR-100-01-Digital-Forensics/assets/113251856/b34d7199-b935-4e31-82a5-dff964d58002)
