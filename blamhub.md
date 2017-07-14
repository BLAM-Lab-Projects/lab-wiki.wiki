## Info
 - Synology DS916+
 - 6.5TB storage (two 8TB disks in RAID 1, two bays available)
 - Plain ol' folders or gitlab (github replacement, but local)

## Using regular filesystem
 - Map network drive (remember reading data across network is slower than if it's on your hard drive)
 - Browser UI (good for single files, bad for anything special)

## Using gitlab instance
 - Gives you *version control*, issue tracking, etc.
 - Account creation is separate from regular interface
 - Admin must create account, set password
 - Generate ssh keys (1 private per computer, paste the public one on gitlab)
   - Use the "git bash" terminal, gives you `ssh-keygen`


## Restrictions
 - Hopkins network only -- VPN probably works (https://support.cs.jhu.edu/wiki/VPN_-_JHU as of 2017)
