# **Video Server Type**

FreeTubeSite supports the following video & thumb servers

* FLV/MP4 VIDEO SERVER
* MOBILE VIDEO SERVER
* HD 480p VIDEO
* HD 720p VIDEO
* THUMBNAIL SERVER
* MOD_SECDOWNLOAD(LIGHTTPD)

**FLV/MP4 VIDEO SERVER**
This is a normal FTP/Web server. FLV/MP4 videos gets uploaded to the FTP server, then served through the URL specified.

**MOBILE VIDEO SERVER**
This is a normal FTP/Web server. Mobile/MP4 video gets uploaded to the FTP server, then served through the URL specified.

**HD 480p VIDEO**
This is a normal FTP/Web server. 480p HD videos gets uploaded to the FTP server, then served through the URL specified.

**HD 720p VIDEO**
This is a normal FTP/Web server. 720p HD videos gets uploaded to the FTP server, then served through the URL specified.

**THUMBNAIL SERVER**
Thumbnail server can be any FTP web server combination. When Thumbnail Server is enabled, the thumbnail for the video gets transferred to this server.

_You can use lighttpd, nginx, apache, iis or any other web server that can serve images. ngnix or lighttpd is recommended for Thumbnail servers._

**MOD_SECDOWNLOAD(LIGHTTPD)**
This is lighttpd web server with mod_secdownload. mod_secdownload created timed link, that will expire after time specified by you. This can be used to prevent bandwidth stealing.