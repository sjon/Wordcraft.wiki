Welcome to the Wordcraft wiki!


Old issues: https://code.google.com/archive/p/wordcraft/issues
----
wordcraft - issue #5

It inserts <br> instead of <br /> for XHTML
Posted on Jun 27, 2008 by Quick Rabbit

What steps will reproduce the problem?

    Go to admin.
    Edit a page or post.
    Press enter to make some space between two paragraphs.

What is the expected output? What do you see instead?

The expected output is <br /> since the templates use XHTML, instead I get <br> that should be for HTML.

What version of the product are you using? On what operating system? 0.3 on Linux

Please provide any additional information below.
Comment #1
Posted on Nov 7, 2008 by Massive Panda

Templates now use HTML 4.
----
wordcraft - issue #13

utf8 characters fail to display properly (includes fix)
Posted on Jan 29, 2009 by Quick Rhino

I've had some trouble getting utf8 characters to display properly, getting weird characters in the output instead of the intended characters. A small patch is below, wich also includes a small addition to the admin pages, adding a link to view the current site (if it's already there somewhere else, I've missed it hugely :p)

output from svn diff:
Index: include/WCDB.php

--- include/WCDB.php (revision 121) +++ include/WCDB.php (working copy) @@ -373,6 +373,7 @@

     $connect_server = (!$server) ? $this-&gt;server : $server;
     $this-&gt;connection = mysqli_connect($this-&gt;server, $this-&gt;user,

$this->password, $this->database); + mysqli_set_charset($this->connection, 'utf8'); /* check connection */ if(!$server){ $error = mysqli_connect_errno();
Index: admin/header.php

--- admin/header.php (revision 121) +++ admin/header.php (working copy) @@ -37,7 +37,7 @@ <div id="rightheader"> <?php if(!empty($WC["user"]["user_name"])) { ?> <p> - Hey <strong><?php echo $WC["user"]["user_name"]; ?></strong>, <a href="logout.php">Logout</a> + Hey <strong><?php echo $WC["user"]["user_name"]; ?></strong>, <a href="<?php echo $WCDATA["base_url"]; ?>/">View Site</a>, <a href="logout.php">Logout</a> </p> <?php } ?> </div>
Comment #1
Posted on Jan 29, 2009 by Quick Rhino

Nice, i've opened a big can of worms so to speak. When using utf-8, everything needs to be utf-8. Some templates, and the admin interface itself, arent using the correct meta tag for this. In admin/header.php, add the following after :

<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">

That should get the admin interface working correctly again. And yes, i've missed the "view blog" link, so the second part of the patch above isn't really needed... :-)
Comment #2
Posted on Feb 21, 2009 by Massive Panda

Good catch. I develop on an all UTF8 system. So, my default connection types are UTF8 in my php.ini.

There is a View Blog link as the last link in the menu bar in the admin.
Comment #3
Posted on Feb 21, 2009 by Massive Panda

Fixed in [126]
Comment #4
Posted on Feb 25, 2009 by Quick Rhino

Not totally fixed yet. The admin pages are still being served as iso-8859 on my system, which means any input is also treated as such. I'll send a patch (with some other fixes) shortly...
Comment #5
Posted on Feb 25, 2009 by Massive Panda

(No comment was entered for this change.)
Comment #6
Posted on Feb 25, 2009 by Massive Panda

Ok, see if [144] fixes things for you.
Comment #7
Posted on Feb 25, 2009 by Quick Rhino

Yup, that fixes it, although i do think you should put the content-type header in the template itself instead of include/output.php

Thanx.
----

wordcraft - issue #15

Add comment blocks to all files an functions
Posted on Feb 22, 2009 by Massive Panda

We need to add PHPDoc style documentation to every file and function.

Status: Accepted

Labels:
Type-Enhancement Priority-Medium Priority-Low 

----

wordcraft - issue #16

htmlspecialchars call is broken in /admin/users.php
Posted on Jun 12, 2009 by Happy Monkey

I am using the current Download version (0.9.1) and the users.php in the Admin Center has several wrong calls of htmlspecialchars.

Namely line 58, 77, 78 and 79.

Quote style and charset are written twice.
Comment #1
Posted on Jan 10, 2010 by Massive Panda

Fixed in r173

Status: Fixed

Labels:
Type-Defect Priority-Medium 

----

wordcraft - issue #18

Comments not escaped in admin
Posted on Sep 10, 2010 by Massive Panda

The comments in the admin are not escaped or formatted. This means a spammy comment could run script.

Status: Accepted

Labels:
Type-Defect Priority-Critical 

----

wordcraft - issue #19

install does not provide about column when creating user
Posted on May 15, 2011 by Happy Elephant

What steps will reproduce the problem? 1. Start a fresh install 2. launch admin/install.php 3. follow pages through creating user

What is the expected output? What do you see instead? mysql error: about does not have a default

What version of the product are you using? On what operating system? 0.10 Windows 7

Please provide any additional information below.

Status: New

Labels:
Type-Defect Priority-Medium 

----

wordcraft - issue #20

wordcraft generating Notice level messages
Posted on May 15, 2011 by Happy Elephant

What steps will reproduce the problem? 1. enable all reporting levels: error_reporting(E_ALL); 2. install and/or run application 3.

What is the expected output? What do you see instead? No notice level messages.

What version of the product are you using? On what operating system? 0.10 Windows 7

Please provide any additional information below. There is no indication in any documentation that Notice level reporting should be disabled. There is a high level of undefined indexes and undefined variables though the application.

Status: New

Labels:
Type-Defect Priority-Medium 

----

wordcraft - issue #21

Use of <?= tags in three files
Posted on May 15, 2011 by Happy Elephant

What steps will reproduce the problem? 1. disable short tags 2. navigate to any of the pages listed below 3.

What is the expected output? What do you see instead? No php code.

What version of the product are you using? On what operating system? 0.10 Windows 7

Please provide any additional information below. comments.php, Line: 100 admin_functions.php, Line: 68 post.php, Line 27 and 34

Status: New

Labels:
Type-Defect Priority-Medium 

----

wordcraft - issue #22

install.php adds indows backslash to base_url
Posted on May 15, 2011 by Happy Elephant

What steps will reproduce the problem? 1. clean install on Windows system 2. review base_url for backslashes. 3.

What is the expected output? What do you see instead? forward slashed

What version of the product are you using? On what operating system? 0.10 Windows 7

Please provide any additional information below.
Comment #1
Posted on May 15, 2011 by Happy Elephant

admin\install.php, Line: 182 uses dirname() to walk back to the root folder. No check is made to convert DIRECTORY_SEPARATOR to a slash.

Status: New

Labels:
Type-Defect Priority-Medium 

----

wordcraft - issue #23

Fatal error: Class 'WCCache' not found
Posted on Oct 19, 2011 by Massive Bear

After i install wordcraft, i receive this error. i dont know what is that problem. please give me that solution

Status: New

Labels:
Type-Defect Priority-Medium 

----








