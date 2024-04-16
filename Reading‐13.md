# Research/Reference/Tools for Module 12 Homework

## Homework Assignments & Readings

[FOR100-01 Web Lecture and Tool overview](https://champlain.instructuremedia.com/lti-app/embed/perspective/Is0rSZvRCP5wKMF8y2xbGA#comments) 

[What is the LAMP stack?](https://www.ibm.com/topics/lamp-stack#:~:text=LAMP%20stands%20for%20Linux%2C%20Apache,Linux%3A%20The%20operating%20system.)

[Internal Investigation - Hints](https://champlain.instructure.com/courses/2216230/pages/internal-investigation-hints?module_item_id=104007411)

## Videos to Watch

[Internet Forensics](https://www.youtube.com/watch?v=WpDSQ18xaXY&list=PLtk7jY8aMHSatfi5GkpQwOcKwBvU96jhS)

## Tools

[DCode™ – Timestamp Decoder](https://www.digital-detective.net/dcode/)

Browser Tools

Below you can find a list of free Internet browsing tools:

[BrowsingHistoryViewLinks to an external site.](https://www.nirsoft.net/utils/browsing_history_view.html)
[IEHistoryViewLinks to an external site.](https://www.nirsoft.net/utils/iehv.html)
[IECacheViewLinks to an external site.](https://www.nirsoft.net/utils/ie_cache_viewer.html)
[ChromeCacheViewLinks to an external site.](https://www.nirsoft.net/utils/chrome_cache_view.html)
[ChromeHistoryViewLinks to an external site.](https://www.nirsoft.net/utils/chrome_history_view.html)
[OtherLinks to an external site.](https://www.nirsoft.net/web_browser_tools.html) NirSoft Browser Tools
[HindsightLinks to an external site.](https://github.com/obsidianforensics/hindsight) for Google Chrome





***

## Internal Investigation - Case hints

[What is a LAMP Stack?Links to an external site.](https://en.wikipedia.org/wiki/LAMP_(software_bundle))

Mounting the E01 file:

FTK Imager

Use FTK Image and then go to File then Image Mounting... then select the image file you want to mount. Also, I would go with "Logical Only" for this case as physical is not needed. Then select the Drive Letter to mount the forensic image to. After that, select the Mount Method, which should be "Block Device / Writable" so we can access those protected directories within the forensic image. Finally, select the location where the "Write Cache Folder" should be stored and then click the Mount button.

How to use Nirsoft tools:

Using ChromeCacheView

In order to investigate the Google Chrome Cache found in the forensic image you mounted, you need to change the default cache location that the tool is using. To do that, all you need to do is go to File then Select Cache Folder and then changing the drive letter to reflect the drive that the forensic image is currently mounted to. After that just click the OK button to proceed. Example: 

Z:\Users\IEUser\AppData\Local\Google\Chrome\User Data\Default\Cache
 

Using ChromeHistoryView

In order to investigate the Google Chrome History found in the forensic image you mounted, you need to change the default cache location that the tool is using. To do that, all you need to do is go to Options then Advanced Options and then changing the drive letter to reflect the drive that the forensic image is currently mounted to. After that just click the OK button to proceed. Example: 

Z:\Users\IEUser\AppData\Local\Google\Chrome\User Data\Default\History
 

Using IECacheView

In order to investigate the Internet Explorer Cache found in the forensic image you mounted, you need to change the default cache location that the tool is using. To do that, all you need to do is go to File then Select Cache Folder and then changing the drive letter to reflect the drive that the forensic image is currently mounted to. After that just click the OK button to proceed. Example: 

Z:\Users\IEUser\AppData\Local\Microsoft\Windows\WebCache
 

 

Using BrowsingHistoryView

In order to investigate all history of browsing activity found in the forensic image you mounted, you need to change the default cache location that the tool is using. To do that, all you need to do is go to Options then Advanced Options and then go to the section saying "Load history from..." and select "Load history from the specified profile (For example: c:\users\admin)" and then in the field below that make sure you type the path to the profile we want to investigate. After that just click the OK button to proceed. Example: 

Z:\Users\IEUser\