# FOR-100 Web Analysis Lab

## Goal: Generate web log data on a virtual desktop environment, acquire it using acquisition tools and analyze it. 

***

## Task 1: Generate Web data on Virtual Machine or Host Lab Machine.

Setup: Access Virtual Machine 

VMware Horizon CDF Persistent Virtual Machine

Visit Viewportal site and select HTML Access 
* https://viewportal.champlain.edu/?includeNativeClientLaunch=true

Log in with your Champlain.edu credentials
 
Open the CDF Persistent Virtual Machine

If you get a connection error, close Chrome, relaunch and log in again to reset the connection. 
 
Open Chrome and browse your favorite safe for work websites. 

10 or so websites should be sufficient. You may download some small files like pdfs and pictures if you like as well. 
* Looked at a few things on chrome and downloaded two files

***

##  Task 2: Launch Axiom Process (May take a while to launch).

Ignore any updates.

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/9d70681e-cbfc-4fea-a036-d87be1058a40)

Don’t hit the back button in your web browser or you will have to restart Chrome to reconnect to your virtual machines. 

Create a new case.

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/026222f0-e914-4e02-8ed5-6fea9bf2230d)

Name case under case number, select browse link and choose folder to save WebLab Files.

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/c54e7fb2-9c47-49df-8069-1b9c382ae766)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/57581113-6cff-47c0-9886-6d414817c8bf)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/f03e9430-8405-455a-85fd-0e13f9c1afa6)

Select computer under evidence sources

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/7c9008e5-6f1b-44d9-b166-70ddbbce3db0)

Then select Windows

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/c855e26b-fafd-4198-86df-090439f9c0bc)

Then select Load Evidence

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/afe5c83f-2a2b-4e95-8b5a-9e749b44b4b4)

Select Files and Folders

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/939ec269-6134-47cc-950c-d1c29f15d09e)

Scroll down and choose the AppData Folder under your user account. This is where web activity is saved. 
* Then hit next

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/3faf05d3-a024-4dc4-a237-690096fa98ec)

Select Go to processing details.

Use default options and select go to artifact details. 

Select Analyze Evidence

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/aedebfba-71a3-4be3-9ac8-31d7b1a0405f)

Program should start analyzing supplied evidence files while it opens Axiom Examine, a partner program that automatically loads results from process and allows analysis of case files and processed results. 

***

## Task 3: Analyze captured images for web artifacts

After a few minutes, you can click load new results at the bottom left if it hasn’t loaded some already.
* Click Load Evidence Once Completed


Categorized results should show up in the top right Artifact categories section. If you ever get lost in the GUI, click the home symbol at the top left to get back to the displayed overview page.

Once you process the evidence there should be a section for Web Related. This acts as a link to view web entries.

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/b41ce444-4361-4e41-a664-17036cb849bd)\

Entries can now be viewed to analyze web activity. The most valuable entries are highlighted such as cache records, cookies, history, and search terms. 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/e4a0ea5d-cdb3-4a85-9fe6-57e30a1fa1c2)


***
## Task 4: Reflection Questions

What sites were visited in the system image?
* Some sites the program grabbed were Chrome Web Store, Target, Champlain.edu, TikTok, Amazon, along with some keywords such as kitten photos and guinea pigs

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/e03b0e7d-9cd4-48c1-8777-c3604ce662a4)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/e572b15d-c7ea-42b2-aab0-a60bd98f6e40)

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/570300eb-51cd-4011-bd6f-d0af4a995aa6)


What times were those sites visited?
* All of these sites were found fairly recently today, but it specifically recorded what exact time those websites were accessed

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/7638bc77-6b3d-4a02-af40-715e1c33999e)

Are you able to find any user search queries?
* The program was able to find me searching up kitten and guinea pig photos. It also noticed that I looked up Champlain College to access their website 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/d809faa7-9836-42cb-a2c6-f9af92ce7b85)

Were any files downloaded?
* Two files were downloaded, the cat-kitten.jpg and the NVA-City-Guineapig-Grass.webp

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/542ee7cf-dea7-4827-b820-574874b3ae4e)

Overall how has your experience been with this lab?
* It wasn't a tough lab to work with! I found it very interesting that this program could search through the entire %appdata% file and find so many web-related, documents, media, searches, and so many other files. I can see that the Magnet AXIOM program is powerful when it's given the right resources, which can be problematic when fallen into the wrong hands. 

Any surprises or insights you want to note?
* I thought the program was only going to find files and searches that I created today for the lab. Instead, it found so many files and searches saved in the %appdata% folder. I chose a VM that doesn't save anything that is done, but that didn't stop Magnet AXIOM from finding extra files. For example, I did not search through TikTok, Amazon, or Linkedin today but those searches are there. Maybe the programs popped up when other websites were loaded in because of connecting links found inside of the searched websites. 

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/4409b797-75aa-4b0c-b2cf-c4d9ab2d4c9b)

