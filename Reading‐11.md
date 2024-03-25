# Research/Reference/Tools for Module 11 Homework

[Acquiring a drive using Magnet's Axiom *Easier Tool*](https://docs.magnetforensics.com/docs/axiom/html/Content/en-us/acquire-computer/acquiring-drive.htm)

[Forensic Images: For Your Viewing Pleasure (Important Read)](https://www.sans.org/white-papers/35447/)

[Encase Basics-1.pptx](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/files/14744777/Encase.Basics-1.pptx)

[Sample-Chain-of-Custody-Form.docx](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/files/14744935/Sample-Chain-of-Custody-Form.docx)

-

## Sanitize (Clean|Wipe|Securely Delete)
Use any of the following tools to sanitize your target drive (one used to store evidence):
* HDShredder, [https://www.miray.de/download/hdshredder.html](https://www.miray.de/download/hdshredder.html)
* DiskWipe, [http://www.diskwipe.org/download.php](http://www.diskwipe.org/download.php)
* CCleaner, [https://www.ccleaner.com/ccleaner/download](https://www.ccleaner.com/ccleaner/download)
* Eraser, [https://sourceforge.net/projects/eraser/](https://sourceforge.net/projects/eraser/)
* DBAN, [https://dban.org/](https://dban.org/)
* etc

## Acquire Evidence
You can use a variety of different tools to collect evidence, below is just a list:
* FTK Imager
* Axiom
* EnCase
* X-Ways Forensics
* Autopsy
* DD (Linux)

[Memory (aka RAM)](https://www.forensicswiki.org/wiki/Tools:Memory_Imaging)

## Hashing & Validation
You can use any of the following tools for hashing and validating your evidence:
* HashCalc, [https://www.slavasoft.com/hashcalc/](https://www.slavasoft.com/hashcalc/)
* HashMyFiles, [https://www.nirsoft.net/utils/hash_my_files.html](https://www.nirsoft.net/utils/hash_my_files.html)
* etc

# Videos to Watch

[For100-02 Lecure and Disk image lab setup](https://champlain.instructuremedia.com/lti-app/embed/perspective/Ez4r9t-piLp243UjkSBDew#comments)

[FOR110-02-Disk Image lab + Hashing](https://champlain.instructuremedia.com/lti-app/embed/perspective/_mMp3uyCaK_4mTaCiRRt0w#comments)

[Hashing Explained](https://blockgeeks.com/guides/what-is-hashing/)

[Collecting and Preserving Digital EvidenceLinks to an external site.](https://www.youtube.com/watch?v=9O8JLQWnrSc)

[Capture Memory with FTK Imager](https://www.youtube.com/watch?v=4gskwPNNcjM)

[Imaging a Hard Drive with EnCase](https://www.youtube.com/watch?v=q3hh-haBGTo)

***

# Chapter 11. "Digital Archaeology: The Art and Science of Digital Forensics")

# `11. Web Forensics`

## `Web Forensics`

Often the focus of an investigation eventually finds its way to what a specific individual has been doing on the Internet. Internal investigations might concentrate on whether violations of company policy have occurred. Civil investigations may search for evidence of information tampering, theft of intellectual property (such as illegal downloads of music or other copyrighted material), or the uploading of corporate information to external sites. Many criminal investigations have turned on the evidence that the suspect performed searches specific to the criminal behavior under investigation. This chapter discusses how such information can be extracted from a suspect computer.

## `Internet Addresses`

In order to access the Internet, an operating system requires an application-level interface between the user and the OS. From a purely technical standpoint, the World Wide Web is merely a very large network. But since it is so large, standard file system managers such as Windows Explorer or the OSX Finder for Macintosh are not up to the task of searching the Web for files. The Web is more complex than a local file system.

Web browsers locate objects on the Web through a **Uniform Resource Locator (URL).** The URL amounts to a user-friendly (sort of, anyway) address to a particular point on the Internet. A typical URL is exemplified in Figure 11.1, which shows the address of a Web page maintained by the author. There are several elements to this address.

![image](https://github.com/LPouliot/Soph-Spring-FOR-100-Digital-Forensics/assets/113251856/9e521b88-9c98-4217-9d3a-89c4a5a21c6b)



