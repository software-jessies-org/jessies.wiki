The latest prebuilt installers are available on [Google Drive](https://drive.google.com/drive/folders/1_6aBsmCOabtka5akRjo87v2JP1ST7FIU).
Older versions are available in [another directory](https://drive.google.com/folderview?id=0BzZNCgKvEkQYZDBNTm1HWThOaEU&usp=drive_web#list).
For me, today, the most recent offerings are at the top, but I may have told Drive to sort by "Last modified".

| Filename | Description |
| --- | --- |
| <code>&lt;product&gt;\_&lt;architecture&gt;.deb</code> | a Debian installer |
| <code>&lt;product&gt;.&lt;architecture&gt;.rpm</code> | a RedHat installer made with alien(1) from the Debian installer |
| <code>&lt;product&gt;.&lt;architecture&gt;.msi</code> | a Windows installer |
| <code>&lt;product&gt;.&lt;architecture&gt;.tar.gz</code> | the Windows build as a plain tarball |
| <code>&lt;product&gt;.zip</code> | a Mac OS X installer, originally a universal binary |
| <code>SJO&lt;product&gt;\_&lt;architecture&gt;.pkg</code> | that rarest of beasts, a Solaris installer |

The migration from code.google.com was for reasons explained at https://code.google.com/p/support/wiki/DownloadsFAQ.

macOS installation has been particularly troublesome.
You need to right click on the .zip file to get a Download option, then follow the advice from https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac because your download didn't come from the "Mac App Store".
You will need to have installed a Java JRE.