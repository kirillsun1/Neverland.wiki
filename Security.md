* We have a lot of problems with security!
* It's possible to get users data just by going to http://vrot.bounceme.net:8080/users.

* SQL injections like http://vrot.bounceme.net:8080/users/2%20OR%201=1 do not work.

* Pictures are not secured. Everyone can get pictures of everyone.

* It is not checked while uploading file that it is a picture.

* There is no place to try javascript injections, because we don't run javascript anywhere.

