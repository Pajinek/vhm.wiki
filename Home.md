This project was moved from http://code.google.com/p/django-apache-ftp-sql/

Administration accounts for manage Django projects on production server ( Apache2, Proftpd and Mysql,.. )

Base property:

*     create production Django project
*     upgrade ..
*     check ..
*     manage .. 

Wiki:

*     Setting Proftpd
*     Setting Cron
*     Setting SVN Update Cron
*     SettingsLogrotate 

Actual:

*     generate apache site config for django/swgi
*     user profiles for django/swgi and proftpd
*     administration: accounts, ftpuser, apache config
*     check size of project - for customer information
*     automatically update projects from svn/git
*     check running django application
*     check expire domain 
*     send emails to developers after upgrade

Feature:

*     mysql support
*     postgres support
*     crypto proftpd
*     automation 

Something as Landscape from Canonical for Ubuntu:
![Landscape Ubuntu](https://raw.githubusercontent.com/Pajinek/vhm/master/doc/images/landscape.png)