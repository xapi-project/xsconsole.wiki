The Python3 conversion has been started and has been mostly done by Ashwin.

Most menu items of xsconsole work as expected!

The only parts which are not working yet are:
- The function checking the root password (needs to be migrated to use e.g. python-pamela for PAM checks)
  - Therefore, anything requiring authentication is not fully tested yet
- The title bar of xsconsole (contains the Product name, time and Dom0 hostname) is not shown yet
- The actions within the submenu "Disks and Storage Repositories"(to list, create, attach them) aren't working yet

Once the password check is working, then we can test changing network and other menu items
- (if auth is fixed then other errors can be fixed)


