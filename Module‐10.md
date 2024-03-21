# Tools for the In-Class Activities
## Other tools and videos can be found in the reading channel 

[Ascii To Hex Site](https://www.asciitohex.com/)

[Number conversion Tool](https://www.rapidtables.com/convert/number/ascii-hex-bin-dec-converter.html)

[Cipher conversion tool](https://cryptii.com/pipes/caesar-cipher)

***

# Open Stego Lab

### Objective: 
* to test out steganography techniques using the open-source tool Open Stego.

### Download:
* Download: [Setup-OpenStego-0.8.6.exe](https://github.com/syvaidya/openstego/releases/download/openstego-0.8.6/Setup-OpenStego-0.8.6.exe) from
* [https://github.com/syvaidya/openstego/releases](https://github.com/syvaidya/openstego/releases) and install on your Windows machine.

### Lab environment:
* [https://viewportal.champlain.edu/portal/webclient/#/home](https://viewportal.champlain.edu/portal/webclient/#/home)

## Directions: 
* Using the Open Stego tool, hide your favorite, school appropriate meme inside of a larger file. 
* You may work with a partner and exchange your carrier files and attempt to retrieve the memes. 

***

## Directions:

Download OpenStego on the VM and open the OpenStego program

Pick Two images, one normal and one to be the hidden message
* Put them in the pictures folder

Choose Hide Data
* Message file = the normal photo
* Cover file = the hidden photo 
* Output sego file = Chose the folder again and named it VerySecrets (It will end up in documents)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/c327651d-49db-4de2-8969-37d02421bec5)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/bcb2e38a-9d2d-4f29-b814-8b14fa61477d)

Now sending it to a friend through email!

Time to Decrypt Friend's hidden photo

Choose Extract Data:
* Inout Stego file = The file that was just given by friend (put the download into documents first)
* Output folder for message file = The folder again it will go to Documents
* Password = Use if needed! I didn't use it 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/9c6a4768-550b-4efb-a30a-865e973681c6)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/864ebbfb-bca0-4523-a838-b526fe9ac5a9)


Meme located!

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/93a46815-97f2-447b-ba1f-cc601b84e558)


***

# Find Hidden Data in Files

## Instructions

There is some data hidden in each file, you are required to find that hidden data. Helpful website for decoding metadata. 
* [https://www.asciitohex.com/Links to an external site.](https://www.asciitohex.com/)

Note: you will need the following [files](https://champlain.instructure.com/courses/2216230/files/298002975/download?wrap=1)[ Download files](https://champlain.instructure.com/courses/2216230/files/298002975/download?download_frd=1)for this activity. Make sure you extract the file so you will be working with the files named: Test01.rtf, Test02.docx, Test03.docx, and Test04.docx


Method 1: 
* Open file, ctrl A to select all data in fields, hightlight/change color of text. Also show hidden formatting via the paragraph symbol in the middle top of Word.

Method 2: 
* Open the file in a hex editor such as HxD and search the top and bottom of the file for hidden data.

Method 3: 
* Unzip compressed files such as docx using 7zip to search for stowaways.

Method 4: 
* Use exiftool to extract hidden metadata from files and use the ascii to hex site to decode potentially encoded data.


***

# Data Hiding Case #1

Task #1: Fix the header and find the correct file extension, in order to get a working file. Write down what you did and why.
* [FILE SIGNATURES TABLE](https://www.garykessler.net/library/file_sigs.html) 

Task #2: Extract all of the metadata found within the file. Make sure you list all those that could identify the owner of the file.
* [Exiftool](https://drive.google.com/file/d/1Jfm9oDA_5ERVlm08heWkA9ZhIiu2JuVN/view)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/a6cb031f-956f-477f-b820-f8d09b0c9741)


Task#3: Use the ASCII to Hex website to convert any found data that was found encoded. Make sure you use the table below to list which encoding was used with each data.
* [Website](https://www.asciitohex.com/)


