I have been  working on the Python3 conversion of "github.com/xapi-project/xsconsole" before the latest change that was pushed this week.

Depending on how further testing turns out, it may be mostly complete already. Missing parts:

- The password check using pam needs an update to a new library
  - old pam libs are not maintained, use pamela
    - https://github.com/FirefighterBlu3/python-pam was last updated more than one year ago
    - https://pypi.org/project/pamela/
      >  
- The title bar (product, time, host) does not show
- The actions within the submenu "Disks and Storage Repositories"(to list, create, attach them) are failing on a TypeError

Once the password check is working, then we can test changing network and other menu items
- After the password check has been fixed, more code can be tested.


