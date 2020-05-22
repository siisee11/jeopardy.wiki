## Problem

* page pointers are different but key is same why?
--> Key is from inode number or file handle, so the key is not unique for each page but for file.
--> key and index number is unique.

* How to print key value?
--> It is easy. See pmdfc.c

* When the linux kenel calls cleancache_get_page?
--> in fs/mpage (mpage_read_page before call bio)

* So, Should we ask pm server whenever get_page called?
--> no, client have small bloom filter to check whether the page is not in pm server.