# Bulk Extractor Lab

Login to vmware horizion

viewportal.champlain.edu

open the forensic VDI

***

Open a web browser and download Bulk extractor

Windows 64bit Installer (GUI)
[bulk_extractor-1.6.0-dev-rec03-windowsinstaller_x64.exeLinks to an external site.](https://www.kazamiya.net/files/projects/bulk_extractor-1.6.0-dev-rec03-windowsinstaller_x64.exe)
(SHA-256: a219eeb4184a8cf23f5645b0c79c0cf7eab457c978ad91a362c0f7624c87925a)

***

Also download Java IF YOU NEED TO

[https://www.java.com/en/download/Links to an external site.](https://www.java.com/en/download/) 

Please download the folder from the network directory: 

studentshared\Letourneau\bulk_extractor

[Google Drive shareLinks to an external site.](https://drive.google.com/drive/folders/1SICBssfFlMV-f_vMLIJZ8mOxBZy7MOBV)

Inside are 3 files:

A system image,

Download instructions,

Lab questions for the system image.

***

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/b57ea13c-0eb4-47ba-962a-b6b5f6047848)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/01c8382f-a16a-4321-8c7d-91f0d75bf4e5)

Use the download to get Bulk Extractor Viewer

Then look for it in the search bar to pull it out 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/bb9d5eff-f61c-4064-a39b-278de539d170)

To use: Look for tools then Run Bulk_Extractor 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/14331954-aa8f-4bd3-addf-9e02c7c1d85c)

One of the left is the viewer

The one on the right is the extractor 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/e9e5c5b9-44d5-4ea7-bf83-d45fe3d5035b)

Select the three dots next to Image file > Change this to All files as it will not find what we are looking for 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/18c49c65-93ef-44a6-82dd-d4078d4dc87c)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/26a85522-5201-41c1-a688-0ef7bd1c339d)

Select the three dots next to the Output Feature Directory > Make a new folder called Output in the Bulk_Extractor folder

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/8d4d097f-c968-4ba7-8cd7-e741a4d395aa)

Include wordlist and **Submit Run**

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/333354bf-8b3f-4fd3-82be-0e27d1c53cb4)

It's Done!

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/974ef715-4864-456c-812d-f428464f1cac)

Head back to the Bulk Viewer

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/f8129e88-6ac6-4015-b242-dbd48ab4a3bc)



***

## Lab Questions:

### Run Bulk extractor against the provided disk image and answer the following questions:

(1) How many phone numbers can you find?

* There are five phone numbers in total. 202-555-0123, 202-555-0197, 202-555-0186, 202-555-0163, 202-555-0170. There is a histogram showing that 202-555-0186 was found twice while other phone numbers were only found once. 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/b78e76cd-8ab6-4970-b17c-a6c26063637f)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/fff85077-5def-4615-8c9f-82d7844a438c)


(2) How many times does Bulk Extractor say the email mailbox "@armyspy.com" is used?

* By locating the email domain histogram, it shows that @armyspy.com was used twice 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/319e1329-38be-4269-be9e-9b6f97b1f48f)


(3) How many credit card numbers does Bulk Extractor pull?

* When looking at the ccn histogram, there were 13 credit cards found 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/fad251f3-1b36-40f2-93c9-4808ac883acf)

* Here are all of the cards found, which were all found legit and strange as they were not supposed to be there 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/3c03e36c-44c0-49f3-b541-1017916bbdbc)


(4) How many docx files are there on this disk?

* When looking at the Windows directory, or windirs.txt, use the feature filter to search for docx. The results were called, "How to steal Credit Cards.docx"

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/3127f843-d52b-494f-be8d-9f0866c152dd)


(5) Run the following keywords against the drive and list your findings for each keyword.

* Head over to wordlist.txt and use the search filter to learn more about the names 

Laurie Ward
* One of the credit card users that was documented 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/e65bd990-d67d-4f6f-82db-e6707760307a)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/318bc7f8-2ef2-4394-b02c-6080370ea355)


Amazon
* Amazon was listed as one of the good sites for purchases with stolen cards

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/8ede83ea-82bb-44ce-9f83-5d05f825c309)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/61e61c63-4e11-41b8-bfe0-0014a549e49c)

Confession
* There is a confession found about stealing credit cards to help pay for video games in small stores. Their name is Joe F. 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/36a22c50-c464-4ab8-8e6c-46436ee1c5cb)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/2fe92c23-90e0-4b71-a426-6f6c01c5aa20)


Position
* There is a letter addressed to Dave about Joe quitting their position as a Pen manufacturer 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/7ac42a94-1af8-4e5c-a87f-67bd394909af)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/6f7ba50f-28ba-48a7-beaa-64402ef5b160)
