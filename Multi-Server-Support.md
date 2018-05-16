### **Multi Server Support**

FreeTubeScript supports optional multiple storage servers to store and serve FLV/MP4, Mobile, 480P, 720P and Thumb files away from your main sites server, to save space and sever load on your main website.

**Storage servers needs**

* Web server (Apache / IIS / lighttpd).
* FTP Access.

Once you added the FTP storage server(s) in the FreeTubeScript admin area, when a new video is uploaded, after the FreeTubeScript converts the files, it will be transfered to FTP storage server(s). Storage servers do not need any special requirements installed, it just need FTP access to upload the video/thumb file.

**Adding Storage Server**

To add storage server, login to FreeTubeScript admin area, click on

* FreeTubeScript Admin Controll Panel > Servers > Add Server

**Now it will ask for the following....**

* Server URL
* FTP Server IP
* FTP Server Username
* FTP Server Password
* FTP Server Folder Name

*For example, if your storage FTP server is on a cpanel server with the below simmlar info....*

* Domain = myvideostore.com
* SERVER IP = 120.120.120.120
* User = videoftp
* Pass = 123456

*Your info will look like*

* Server URL = http://www.myvideostore.com *FTP Server Domain Name*
* FTP Server IP = 120.120.120.120
* FTP Server Username = videoftp
* FTP Server Password = 123456
* FTP Server Folder Name = public_html

*Enter the folder name as public_html for cpanel servers, then the video/thumb files can be downloded from the url http://www.myvideostorage.com/filename.extn*
*For plesk, you may need to use "httpdocs" as the folder*
*For other servers "www" may be the folder name.*

**If you need to use a sub folder, use**

* FTP Server Folder Name = public_html/folder

In this case, the file download url will be http://www.myvideostore.com/folder/filename.extn

So you shoule change Server Url with

* Server URL = http://www.myvideostorage.com/folder

**Once you added a server, make sure it is active at**

* FreeTubeScript Admin Controll Panel > Servers > List Server

Then upload a video, if video/thumb is not playing, check the FTP server and see if video/thumb is available on the server. If video is available and is not playing, try to download the file with url and make sure you are able to download the video/thumb with the url http://www.myvideostorage.com/folder/filename.extn

You can check the debug log after uploading a video/thumb to see if video/thumb was uploaded to FTP server or not. If FTP server is down or login details are not correct, video/thumb will be uploaded to local folder instead.

You will need outgoing port 21 open on your firewall to upload to remote storage server, for most servers this will be open. If connection to the remote server fails even when server is online, you need to make sure firewall is not blocking port 21.