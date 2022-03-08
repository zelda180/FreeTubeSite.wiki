========================================================================================
````````````````````````````````````````````````````````````````````````````````````````
## **FreeTubeSite Requirements**
````````````````````````````````````````````````````````````````````````````````````````
* PHP 7.1.8 or higher
* MySQL (Version 5.6.37 or higher)
* MySQLi (http://www.php.net/manual/en/book.mysqli.php) *Comes With Most PHP Installs*
* GD Library 2 or higher *Comes With Most PHP Installs*
* mbstring (http://in.php.net/mbstring) *Comes With Most PHP Installs*
* curl *Comes With Most PHP Installs*
* Linux 64 bit Server (Cent OS/RHEL/Ubuntu etc.) *Ubuntu Preferred* **WINDOWS Not Supported**
* Apache Web Server (WITH MOD REWRITE & "AllowOverride All" IN CONFIG FILE) 
* In the file "/etc/apache2/sites-enabled/000-default" change the line:
AllowOverride None
Change this to:
AllowOverride All
* .htaccess support *Comes With Most Apache Installs*
* FFMPEG with h264 support  (THE LINUX 64 bit Static Build IS INCLUDED WITH SCRIPT. Should work on most Linux 64 bit boxes)<br>
 (You can download static builds or use the souece https://ffmpeg.org/download.html)
* qt-faststart (http://ffmpeg.org/doxygen/trunk/qt-faststart_8c_source.html) (INCLUDED WITH SCRIPT)
* mplayer + Mencoder (http://www.mplayerhq.hu/design7/dload.html) *Optional But Recommended*

========================================================================================
````````````````````````````````````````````````````````````````````````````````````````
## **PHP Configuration** *Most PHP Installs Do Not Need To Be Changed And Will Work Fine*
````````````````````````````````````````````````````````````````````````````````````````
* safe_mode = off
* register_globals = off
* open_basedir = (no value)
* output_buffering = on
* upload_max_filesize = 200M (or more)
* post_max_size = 200M (or more)
* max_execution_time = 6000 (or more)
* max_input_time = 6000 (or more)
* memory_limit = 128M (or more)
* display_errors = On
* file_uploads = On
* session.gc_maxlifetime = 14000 (or more)

========================================================================================
````````````````````````````````````````````````````````````````````````````````````````
## ** Web Server**
````````````````````````````````````````````````````````````````````````````````````````
* You must have a VPS OR Dedicated Server with Linux 64 bit. For small/test sites, Some shared hosting may work IF the requirements above are installed AND you can change the PHP settings.
* Bare LAMP Linux server with FFMPEG & mplayer + Mencoder works fine.
* Cpanel is optional and works fine.