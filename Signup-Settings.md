<div class="page-header">
    <h1>Signup Settings</h1>
</div>

<ul>
    <li><a class="page-scroll" href="#signup_enable">Allow User Signup</a></li>
    <li><a class="page-scroll" href="#signup_verify">Signup Verification</a></li>
    <li><a class="page-scroll" href="#notify_signup">Notify Signup</a></li>
    <li><a class="page-scroll" href="#recaptcha_sitekey">reCaptcha Site Key</a></li>
    <li><a class="page-scroll" href="#recaptcha_secretkey">reCaptcha Secret Key</a></li>
    <li><a class="page-scroll" href="#enable_recaptcha">How to enable reCaptcha</a></li>
    <li><a class="page-scroll" href="#signup_dob">Date of Birth on Signup</a></li>
    <li><a class="page-scroll" href="#signup_auto_friend">Default Friend</a></li>
    <li><a class="page-scroll" href="#signup_age_min">Age Minimum</a></li>
    <li><a class="page-scroll" href="#signup_age_min_enforce">Age Minimum Enforce</a></li>
</ul>

<br>

<a href="#signup_enable" id="signup_enable">
    <h3>Allow User Signup</h3>
</a> 

<p><strong>Values : <span class="text-success">Yes</span>/<span class="text-danger">No</span></strong></p>
<p>If Allow User Signup is set to No, new users will not able to signup.</p>


<hr>


<a href="#signup_verify" id="signup_verify">
    <h3>Signup Verification</h3>
</a>

<p><strong>Values : <span class="text-success">Enabled</span>/<span class="text-danger">Disabled</span></strong></p>
 <p>If signup verification is set to Enabled, after signup, user will be send a verification email, user need to click on the link in this email to verify his account. Only after verification, user will be able to login.</p>


<hr>

<a href="#notify_signup" id="notify_signup">
    <h3>Notify Signup</h3>
</a>

<p><strong>Values : <span class="text-success">Enabled</span>/<span class="text-danger">Disabled</span></strong></p>
<p>If Notify Signup is set Enabled, when new user signup, admin will get an email notification of new user signup.</p>


<hr>
<a href="#recaptcha_sitekey" id="recaptcha_sitekey">
    <h3>reCaptcha Site Key</h3>
</a>

<p>You need to sign up for an API key pair for your site, see<a href="https://github.com/zelda180/FreeTubeSite/wiki/Signup-Settings#enable_recaptcha">https://github.com/zelda180/FreeTubeSite/wiki/Signup-Settings#enable_recaptcha</a></p>


<hr>

<a href="#recaptcha_secretkey" id="recaptcha_secretkey">
    <h3>reCaptcha Secret Key</h3>
</a>

<a href="#enable_recaptcha" id="enable_recaptcha">
    <h3>How to enable reCaptcha</h3>
</a>

<p>Enabling reCaptacha helps protect your site against spam, malicious registrations and other forms of attacks where computers try to disguise themselves as a human</p>

<h4>Step 1</h4>

<p>First, we need an API key, so head on over to <a href="https://www.google.com/recaptcha/admin" target="_blank">https://www.google.com/recaptcha/admin</a>. To gain access to this page you’ll need to be logged into a Google account. You’ll be asked to register your website, so give it a suitable name, then list domains where this particular reCAPTCHA will be used.</p>

<h4>Step 2</h4>

<p>With that done you’ll be given a site key and its Secret key:</p>

<h4>Step 3</h4>

<p>Login to the FreeTubeSite admin area - > Configuration -> Signup Settings -> Enable Captcha - > Yes, then enter reCaptcha Site Key and reCaptcha Secret Key</p>

<br>

<hr>
<a href="#signup_dob" id="signup_dob">
    <h3>Date of Birth on Signup</h3>
</a>

<p><strong>Values : <span class="text-success">Yes</span>/<span class="text-danger">No</span></strong></p>
<p>If Date of Birth on Signup set to Yes, when visitor signup they will be shown a field to enter visitor's data of birth.</p>


<hr>

<a href="#signup_age_min" id="signup_age_min">
    <h3> Age Minimum</h3>
</a>

<p><strong>Values : <span class="text-success">Minimum Age(18)</span></strong></p>
<p>Find age with Date of Bith and block users from signup who have age below Minimum Age. It will function only when Age Minimum Enforce set to Yes.</p>

<hr>

<a href="#signup_age_min_enforce" id="signup_age_min_enforce">
    <h3> Age Minimum Enforce</h3>
</a>


<p><strong>Values : <span class="text-success">Yes</span>/<span class="text-danger">No</span></strong></p>
<p>If Age Minimum Enforce set to Yes, only users who have age equal or above of Minimum Age will be allowed to signup.</p>
   
<hr>

<a href="#signup_auto_friend" id="signup_auto_friend">
    <h3> Default Friend</h3>
</a>

<p><strong>Values : <span class="text-success">a valid FreeTubeSite username</span></strong></p>
<p>If Default Friend is not empty (a valid FreeTubeSite username), when a visitor signsup this user will be automatically added as friend.</p>
<br>