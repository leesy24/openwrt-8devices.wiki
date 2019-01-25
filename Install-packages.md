Ref.
- https://www.linuxquestions.org/questions/linux-newbie-8/how-to-install-a-package-using-opkg-from-a-piped-search-result-4175580790/
```
opkg list | grep packagename | awk '{print $1}' | xargs opkg install
```