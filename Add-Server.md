# **Add A Remote Storage Server**

You can add as many remote storage servers as you need for FLV/MP4, Mobile, 480P, 720P videos and thumbnails.

* Server URL:
Enter url of the server, no trailing slash.

* FTP Server IP:
Enter IP address for FTP Server.

* FTP Server Username:
Enter FTP user name.

* FTP Server Password:
Enter FTP Password.

* FTP Server Folder Name:
Enter folder name where files need to be uploaded to be accessed by the url specified above.

For example, if you are uploading to a Cpanel account, you need to enter "/public_html" as folder. You can upload a test file, lets say test.txt to the folder, then you should be able to access it with the URL http://YourVideoServer.EXT/test.txt

Server Type:
Values: 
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

_For more info, visit_
[http://redmine.lighttpd.net/wiki/lighttpd/Docs:ModSecDownload](http://redmine.lighttpd.net/wiki/lighttpd/Docs:ModSecDownload)
[http://blog.lighttpd.net/articles/2006/03/09/flv-streaming-with-lighttpd](http://blog.lighttpd.net/articles/2006/03/09/flv-streaming-with-lighttpd)

**NginX (ngx_http_secure_link_module)**
**Sample configuration file**

    server {
        listen   IP_ADDR_HERE:80;
        server_name s1.videoserver.com;
        access_log /var/log/nginx/s1.videoserver.com.log;
        error_log /var/log/nginx/s1.videoserver.com.error_log;
        location ~ ^/media/(?<secure>[\w\-=]+,\d+)(?<file>/.*\.flv)$ {
            secure_link $secure;
            secure_link_md5 $secure_link_expires.$file.SECRET_CODE_HERE;
            if ($secure_link = "") { return 403; }
            if ($secure_link = "0") { return 410; }
            alias  /home/s1.videoserver.com/private/$file;
            flv;
        }
    }

_Visit The Links Below For More Info_
[http://nginx.org/en/docs/http/ngx_http_secure_link_module.html](http://nginx.org/en/docs/http/ngx_http_secure_link_module.html)
[http://wiki.nginx.org/HttpSecureLinkModule](http://wiki.nginx.org/HttpSecureLinkModule)