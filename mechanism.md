Microsoft Windows [Version 10.0.22631.6199]
(c) Microsoft Corporation. All rights reserved.

C:\Users\user\OneDrive\Desktop\my repos>mkdir git-production-workflows

C:\Users\user\OneDrive\Desktop\my repos>cd git-productionwork-flows
The system cannot find the path specified.

C:\Users\user\OneDrive\Desktop\my repos>cd git-production-workflows

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "studentA.md" >> git-production-workflows

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git init
Initialized empty Git repository in C:/Users/user/OneDrive/Desktop/my repos/git-production-workflows/.git/

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "studentname:john doe, grade:a+, rollno:987654321, adress:india" >> studentA.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add studentA.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m "studentArecord"
[master (root-commit) 1c1f09e] studentArecord
 1 file changed, 1 insertion(+)
 create mode 100644 studentA.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "studentB.md"
"studentB.md"

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "studentname:john snow, grade:c, rollno:123456789, adress:bangladesh" >> studentB.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "logincredentials.md"
"logincredentials.md"

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo"studentA:username:doejohn && password:india987654321" >> logincredentials.md
The filename, directory name, or volume label syntax is incorrect.

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo"studentA:username:doejohn && password:india987654321" >> logincredentials.md
The filename, directory name, or volume label syntax is incorrect.

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "studentA:username:doejohn && password:india987654321" >> logincredentials.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add studentB.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m"studentBrecords"
[master e382682] studentBrecords
 1 file changed, 1 insertion(+)
 create mode 100644 studentB.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add logincredentials.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m"studentAcredentials"
[master b2f69ea] studentAcredentials
 1 file changed, 1 insertion(+)
 create mode 100644 logincredentials.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "studentB:username:snowjohn && password:987654321bangladesh" >> logincredentials.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add logincredentials.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m"studentBcredentials"
[master f34070d] studentBcredentials
 1 file changed, 1 insertion(+)

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        git-production-workflows

nothing added to commit but untracked files present (use "git add" to track)

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>del git-production-workflows

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git status
On branch master
nothing to commit, working tree clean

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log
commit f34070d4e95dbcd35955815f666a94e2b77c2d4d (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --stat
commit f34070d4e95dbcd35955815f666a94e2b77c2d4d (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

 logincredentials.md | 1 +
 1 file changed, 1 insertion(+)

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

 logincredentials.md | 1 +
 1 file changed, 1 insertion(+)

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

 studentB.md | 1 +
 1 file changed, 1 insertion(+)

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

 studentA.md | 1 +
 1 file changed, 1 insertion(+)

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --graph --oneline
* f34070d (HEAD -> master) studentBcredentials
* b2f69ea studentAcredentials
* e382682 studentBrecords
* 1c1f09e studentArecord

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log -p
commit f34070d4e95dbcd35955815f666a94e2b77c2d4d (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

diff --git a/logincredentials.md b/logincredentials.md
index d924ad3..c81fd5c 100644
--- a/logincredentials.md
+++ b/logincredentials.md
@@ -1 +1,2 @@
 "studentA:username:doejohn && password:india987654321"
+"studentB:username:snowjohn && password:987654321bangladesh"

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

diff --git a/logincredentials.md b/logincredentials.md
new file mode 100644
index 0000000..d924ad3
--- /dev/null
+++ b/logincredentials.md
@@ -0,0 +1 @@
+"studentA:username:doejohn && password:india987654321"

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

diff --git a/studentB.md b/studentB.md
new file mode 100644
index 0000000..52cd78d
--- /dev/null
+++ b/studentB.md
@@ -0,0 +1 @@
+"studentname:john snow, grade:c, rollno:123456789, adress:bangladesh"

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

diff --git a/studentA.md b/studentA.md
new file mode 100644
index 0000000..7b73fbd
--- /dev/null
+++ b/studentA.md
@@ -0,0 +1 @@
+"studentname:john doe, grade:a+, rollno:987654321, adress:india"

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log author"furqaan.io"
fatal: ambiguous argument 'authorfurqaan.io': unknown revision or path not in the working tree.
Use '--' to separate paths from revisions, like this:
'git <command> [<revision>...] -- [<file>...]'

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --author"furqaan.io"
fatal: unrecognized argument: --authorfurqaan.io

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log -author"furqaan.io"
fatal: unrecognized argument: -thorfurqaan.io

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log -author="furqaan.io"
fatal: unrecognized argument: -thor=furqaan.io

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log author="furqaan.io"
fatal: ambiguous argument 'author=furqaan.io': unknown revision or path not in the working tree.
Use '--' to separate paths from revisions, like this:
'git <command> [<revision>...] -- [<file>...]'

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --author= "furqaan.io"
fatal: ambiguous argument 'furqaan.io': unknown revision or path not in the working tree.
Use '--' to separate paths from revisions, like this:
'git <command> [<revision>...] -- [<file>...]'

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --author="furqaan.io"
commit f34070d4e95dbcd35955815f666a94e2b77c2d4d (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log -s
commit f34070d4e95dbcd35955815f666a94e2b77c2d4d (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log -n2
commit f34070d4e95dbcd35955815f666a94e2b77c2d4d (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log studentA.md
commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log logincredentials.md
commit f34070d4e95dbcd35955815f666a94e2b77c2d4d (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "studentsquestionpapers.md"
"studentsquestionpapers.md"

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "question number 1,2,3,8,9,11" >> studentsquestionpaper.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "studentsbooks.md"
"studentsbooks.md"

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "chapternumber:1,2,3,4,5,6,7,8,9,10" >> studentsbooks.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add studentsquestionpapers.md
fatal: pathspec 'studentsquestionpapers.md' did not match any files

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add studentsquestionpapers.md
fatal: pathspec 'studentsquestionpapers.md' did not match any files

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add studentsquestionpaper.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m "questionpapers"
[master 584b1d5] questionpapers
 1 file changed, 1 insertion(+)
 create mode 100644 studentsquestionpaper.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add studentbooks.md
fatal: pathspec 'studentbooks.md' did not match any files

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add studentsbooks.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m "books"
[master 66d8d0e] books
 1 file changed, 1 insertion(+)
 create mode 100644 studentsbooks.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "confidentialstudentinfo.md"
"confidentialstudentinfo.md"

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "studentA: bank A/C no:abc7896 && password:hello@123 and studentB: bank A/C no:xyz123 && password:shallow@123" >> confidentialstudentinfo.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "confidentialstudentinfo" >> .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m"bankinfo"
[master ad9dcbc] bankinfo
 1 file changed, 1 insertion(+)
 create mode 100644 .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        confidentialstudentinfo.md

nothing added to commit but untracked files present (use "git add" to track)

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>confidentialgit reset --soft HEAD~1
'confidentialgit' is not recognized as an internal or external command,
operable program or batch file.

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git reset --soft HEAD~1

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "confidentialstudentinfo.md" >> .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add .ignore
fatal: pathspec '.ignore' did not match any files

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m"bankaccountinfo"
[master f02223f] bankaccountinfo
 1 file changed, 2 insertions(+)
 create mode 100644 .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        confidentialstudentinfo.md

nothing added to commit but untracked files present (use "git add" to track)

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git reset --soft HEAD~1

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo confidentialstudentinfo.md >> .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m"confidentialbankinfo"
[master d05f811] confidentialbankinfo
 1 file changed, 3 insertions(+)
 create mode 100644 .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git status
On branch master
nothing to commit, working tree clean

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --stat
commit d05f811f5da2c99fb744f923d43fe15addc9ffaa (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:53:45 2026 +0530

    confidentialbankinfo

 .gitignore | 3 +++
 1 file changed, 3 insertions(+)

commit 66d8d0e466cba29d632ef8839a61f7e348eb31be
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:49 2026 +0530

    books

 studentsbooks.md | 1 +
 1 file changed, 1 insertion(+)

commit 584b1d5adbe7a89df9518d9a9eb0f4d4e215078c
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:13 2026 +0530

    questionpapers

 studentsquestionpaper.md | 1 +
 1 file changed, 1 insertion(+)

commit f34070d4e95dbcd35955815f666a94e2b77c2d4d
Author: furqaan-io <furqaanmanzoor315@gmail.com>
commit d05f811f5da2c99fb744f923d43fe15addc9ffaa (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:53:45 2026 +0530

    confidentialbankinfo

 .gitignore | 3 +++
 1 file changed, 3 insertions(+)

commit 66d8d0e466cba29d632ef8839a61f7e348eb31be
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:49 2026 +0530

    books

 studentsbooks.md | 1 +
 1 file changed, 1 insertion(+)

commit 584b1d5adbe7a89df9518d9a9eb0f4d4e215078c
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:13 2026 +0530

    questionpapers

 studentsquestionpaper.md | 1 +
 1 file changed, 1 insertion(+)

commit f34070d4e95dbcd35955815f666a94e2b77c2d4d
Author: furqaan-io <furqaanmanzoor315@gmail.com>

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log
commit d05f811f5da2c99fb744f923d43fe15addc9ffaa (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:53:45 2026 +0530

    confidentialbankinfo

commit 66d8d0e466cba29d632ef8839a61f7e348eb31be
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:49 2026 +0530

    books

commit 584b1d5adbe7a89df9518d9a9eb0f4d4e215078c
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:13 2026 +0530

    questionpapers

commit f34070d4e95dbcd35955815f666a94e2b77c2d4d
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log -p
commit d05f811f5da2c99fb744f923d43fe15addc9ffaa (HEAD -> master)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:53:45 2026 +0530

    confidentialbankinfo

diff --git a/.gitignore b/.gitignore
new file mode 100644
index 0000000..e86e649
--- /dev/null
+++ b/.gitignore
@@ -0,0 +1,3 @@
+"confidentialstudentinfo"
+"confidentialstudentinfo.md"
+confidentialstudentinfo.md

commit 66d8d0e466cba29d632ef8839a61f7e348eb31be
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:49 2026 +0530

    books

diff --git a/studentsbooks.md b/studentsbooks.md
new file mode 100644
index 0000000..b5227b9
--- /dev/null
+++ b/studentsbooks.md
@@ -0,0 +1 @@
+"chapternumber:1,2,3,4,5,6,7,8,9,10"

commit 584b1d5adbe7a89df9518d9a9eb0f4d4e215078c
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:13 2026 +0530

    questionpapers

diff --git a/studentsquestionpaper.md b/studentsquestionpaper.md
new file mode 100644
index 0000000..74fae79
--- /dev/null
+++ b/studentsquestionpaper.md
@@ -0,0 +1 @@
+"question number 1,2,3,8,9,11"

commit f34070d4e95dbcd35955815f666a94e2b77c2d4d
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

diff --git a/logincredentials.md b/logincredentials.md
index d924ad3..c81fd5c 100644
--- a/logincredentials.md
+++ b/logincredentials.md
@@ -1 +1,2 @@
 "studentA:username:doejohn && password:india987654321"
+"studentB:username:snowjohn && password:987654321bangladesh"

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

diff --git a/logincredentials.md b/logincredentials.md
new file mode 100644
index 0000000..d924ad3
--- /dev/null
+++ b/logincredentials.md
@@ -0,0 +1 @@
+"studentA:username:doejohn && password:india987654321"

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

diff --git a/studentB.md b/studentB.md
new file mode 100644
index 0000000..52cd78d
--- /dev/null
+++ b/studentB.md
@@ -0,0 +1 @@
+"studentname:john snow, grade:c, rollno:123456789, adress:bangladesh"

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

diff --git a/studentA.md b/studentA.md
new file mode 100644
index 0000000..7b73fbd
--- /dev/null
+++ b/studentA.md
@@ -0,0 +1 @@
+"studentname:john doe, grade:a+, rollno:987654321, adress:india"

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git remote add origin https://github.com/furqaan-io/git-production-workflows.git

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git push -u origin main
error: src refspec main does not match any
error: failed to push some refs to 'https://github.com/furqaan-io/git-production-workflows.git'

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git branch -M main

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git push -u origin main
To https://github.com/furqaan-io/git-production-workflows.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/furqaan-io/git-production-workflows.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git pull origin main --allow-unrelated-histories
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 878 bytes | 79.00 KiB/s, done.
From https://github.com/furqaan-io/git-production-workflows
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> origin/main
Merge made by the 'ort' strategy.
 README.md | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 README.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git push -u origin main
Enumerating objects: 24, done.
Counting objects: 100% (24/24), done.
Delta compression using up to 12 threads
Compressing objects: 100% (20/20), done.
Writing objects: 100% (23/23), 2.27 KiB | 580.00 KiB/s, done.
Total 23 (delta 5), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (5/5), done.
To https://github.com/furqaan-io/git-production-workflows.git
   82b7354..b2fd2ce  main -> main
branch 'main' set up to track 'origin/main'.

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --author="fuurqaan.io"

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --author="fuurqaan.io"

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>
C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>
C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>
C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>
C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>
C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --author="furqaan.io"
commit b2fd2ce8b9b94079dd0239d9673dc569ddd5ec3f (HEAD -> main, origin/main)
Merge: d05f811 82b7354
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 03:03:38 2026 +0530

    Merge branch 'main' of https://github.com/furqaan-io/git-production-workflows

commit d05f811f5da2c99fb744f923d43fe15addc9ffaa
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:53:45 2026 +0530

    confidentialbankinfo

commit 66d8d0e466cba29d632ef8839a61f7e348eb31be
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:49 2026 +0530

    books

commit 584b1d5adbe7a89df9518d9a9eb0f4d4e215078c
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:13 2026 +0530

    questionpapers

commit f34070d4e95dbcd35955815f666a94e2b77c2d4d
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --stat
commit b2fd2ce8b9b94079dd0239d9673dc569ddd5ec3f (HEAD -> main, origin/main)
Merge: d05f811 82b7354
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 03:03:38 2026 +0530

    Merge branch 'main' of https://github.com/furqaan-io/git-production-workflows

commit d05f811f5da2c99fb744f923d43fe15addc9ffaa
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:53:45 2026 +0530

    confidentialbankinfo

 .gitignore | 3 +++
 1 file changed, 3 insertions(+)

commit 66d8d0e466cba29d632ef8839a61f7e348eb31be
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:49 2026 +0530

    books

 studentsbooks.md | 1 +
 1 file changed, 1 insertion(+)

commit 584b1d5adbe7a89df9518d9a9eb0f4d4e215078c
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:13 2026 +0530

    questionpapers

 studentsquestionpaper.md | 1 +
 1 file changed, 1 insertion(+)

commit f34070d4e95dbcd35955815f666a94e2b77c2d4d
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

 logincredentials.md | 1 +
 1 file changed, 1 insertion(+)

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

 logincredentials.md | 1 +
 1 file changed, 1 insertion(+)

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

 studentB.md | 1 +
 1 file changed, 1 insertion(+)

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

 studentA.md | 1 +
 1 file changed, 1 insertion(+)

commit 82b73546a59a6bb7061ceee800c73df1191a475c
Author: Furkan Manzoor <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:02:47 2026 +0530

    Initial commit

 README.md | 1 +
 1 file changed, 1 insertion(+)

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git rm --cached logincredentials.md
rm 'logincredentials.md'

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo logincredentials.md >> .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add .gitignore

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m"idpasswords"
[main bd64e64] idpasswords
 2 files changed, 1 insertion(+), 2 deletions(-)
 delete mode 100644 logincredentials.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git push
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 325 bytes | 325.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/furqaan-io/git-production-workflows.git
   b2fd2ce..bd64e64  main -> main

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --stat
commit bd64e642dea64088dd377fa2a3883ec4c396fb32 (HEAD -> main, origin/main)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 03:11:30 2026 +0530

    idpasswords

 .gitignore          | 1 +
 logincredentials.md | 2 --
 2 files changed, 1 insertion(+), 2 deletions(-)

commit b2fd2ce8b9b94079dd0239d9673dc569ddd5ec3f
Merge: d05f811 82b7354
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 03:03:38 2026 +0530

    Merge branch 'main' of https://github.com/furqaan-io/git-production-workflows

commit d05f811f5da2c99fb744f923d43fe15addc9ffaa
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:53:45 2026 +0530

    confidentialbankinfo

 .gitignore | 3 +++
 1 file changed, 3 insertions(+)

commit 66d8d0e466cba29d632ef8839a61f7e348eb31be
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:49 2026 +0530

    books

 studentsbooks.md | 1 +
 1 file changed, 1 insertion(+)

commit 584b1d5adbe7a89df9518d9a9eb0f4d4e215078c
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:13 2026 +0530

    questionpapers

 studentsquestionpaper.md | 1 +
 1 file changed, 1 insertion(+)

commit f34070d4e95dbcd35955815f666a94e2b77c2d4d
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

 logincredentials.md | 1 +
 1 file changed, 1 insertion(+)

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

 logincredentials.md | 1 +
 1 file changed, 1 insertion(+)

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

 studentB.md | 1 +
 1 file changed, 1 insertion(+)

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

 studentA.md | 1 +
 1 file changed, 1 insertion(+)

commit 82b73546a59a6bb7061ceee800c73df1191a475c
Author: Furkan Manzoor <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:02:47 2026 +0530

    Initial commit

 README.md | 1 +
 1 file changed, 1 insertion(+)

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log -p
commit bd64e642dea64088dd377fa2a3883ec4c396fb32 (HEAD -> main, origin/main)
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 03:11:30 2026 +0530

    idpasswords

diff --git a/.gitignore b/.gitignore
index e86e649..2bd9f25 100644
--- a/.gitignore
+++ b/.gitignore
@@ -1,3 +1,4 @@
 "confidentialstudentinfo"
 "confidentialstudentinfo.md"
 confidentialstudentinfo.md
+logincredentials.md
diff --git a/logincredentials.md b/logincredentials.md
deleted file mode 100644
index c81fd5c..0000000
--- a/logincredentials.md
+++ /dev/null
@@ -1,2 +0,0 @@
-"studentA:username:doejohn && password:india987654321"
-"studentB:username:snowjohn && password:987654321bangladesh"

commit b2fd2ce8b9b94079dd0239d9673dc569ddd5ec3f
Merge: d05f811 82b7354
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 03:03:38 2026 +0530

    Merge branch 'main' of https://github.com/furqaan-io/git-production-workflows

commit d05f811f5da2c99fb744f923d43fe15addc9ffaa
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:53:45 2026 +0530

    confidentialbankinfo

diff --git a/.gitignore b/.gitignore
new file mode 100644
index 0000000..e86e649
--- /dev/null
+++ b/.gitignore
@@ -0,0 +1,3 @@
+"confidentialstudentinfo"
+"confidentialstudentinfo.md"
+confidentialstudentinfo.md

commit 66d8d0e466cba29d632ef8839a61f7e348eb31be
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:49 2026 +0530

    books

diff --git a/studentsbooks.md b/studentsbooks.md
new file mode 100644
index 0000000..b5227b9
--- /dev/null
+++ b/studentsbooks.md
@@ -0,0 +1 @@
+"chapternumber:1,2,3,4,5,6,7,8,9,10"

commit 584b1d5adbe7a89df9518d9a9eb0f4d4e215078c
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:34:13 2026 +0530

    questionpapers

diff --git a/studentsquestionpaper.md b/studentsquestionpaper.md
new file mode 100644
index 0000000..74fae79
--- /dev/null
+++ b/studentsquestionpaper.md
@@ -0,0 +1 @@
+"question number 1,2,3,8,9,11"

commit f34070d4e95dbcd35955815f666a94e2b77c2d4d
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:20:18 2026 +0530

    studentBcredentials

diff --git a/logincredentials.md b/logincredentials.md
index d924ad3..c81fd5c 100644
--- a/logincredentials.md
+++ b/logincredentials.md
@@ -1 +1,2 @@
 "studentA:username:doejohn && password:india987654321"
+"studentB:username:snowjohn && password:987654321bangladesh"

commit b2f69ead3866cc6ab5b588f5221a43c2d9761b9b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:18:44 2026 +0530

    studentAcredentials

diff --git a/logincredentials.md b/logincredentials.md
new file mode 100644
index 0000000..d924ad3
--- /dev/null
+++ b/logincredentials.md
@@ -0,0 +1 @@
+"studentA:username:doejohn && password:india987654321"

commit e382682cd6a0eff53dc6cd63a4c91d46ecb923d5
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:17:40 2026 +0530

    studentBrecords

diff --git a/studentB.md b/studentB.md
new file mode 100644
index 0000000..52cd78d
--- /dev/null
+++ b/studentB.md
@@ -0,0 +1 @@
+"studentname:john snow, grade:c, rollno:123456789, adress:bangladesh"

commit 1c1f09edcc745fe7cf4d6022f25e2febbdb5f40b
Author: furqaan-io <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:09:22 2026 +0530

    studentArecord

diff --git a/studentA.md b/studentA.md
new file mode 100644
index 0000000..7b73fbd
--- /dev/null
+++ b/studentA.md
@@ -0,0 +1 @@
+"studentname:john doe, grade:a+, rollno:987654321, adress:india"

commit 82b73546a59a6bb7061ceee800c73df1191a475c
Author: Furkan Manzoor <furqaanmanzoor315@gmail.com>
Date:   Mon Dec 21 02:02:47 2026 +0530

    Initial commit

diff --git a/README.md b/README.md
new file mode 100644
index 0000000..2711aee
--- /dev/null
+++ b/README.md
@@ -0,0 +1 @@
+# git-production-workflows
\ No newline at end of file

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --online
fatal: unrecognized argument: --online

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git log --oneline
bd64e64 (HEAD -> main, origin/main) idpasswords
b2fd2ce Merge branch 'main' of https://github.com/furqaan-io/git-production-workflows
d05f811 confidentialbankinfo
66d8d0e books
584b1d5 questionpapers
f34070d studentBcredentials
b2f69ea studentAcredentials
e382682 studentBrecords
1c1f09e studentArecord
82b7354 Initial commit

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git revert 584b1d5
[main 67cb437] Revert "questionpapers"
 1 file changed, 1 deletion(-)
 delete mode 100644 studentsquestionpaper.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git push
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 276 bytes | 276.00 KiB/s, done.
Total 2 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/furqaan-io/git-production-workflows.git
   bd64e64..67cb437  main -> main

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git revert 66d8d0e
[main 8b647b6] Revert "books"
 1 file changed, 1 deletion(-)
 delete mode 100644 studentsbooks.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git push
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 270 bytes | 270.00 KiB/s, done.
Total 2 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/furqaan-io/git-production-workflows.git
   67cb437..8b647b6  main -> main

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo "mechanism.md"
"mechanism.md"

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add mechanism.md
fatal: pathspec 'mechanism.md' did not match any files

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add mechanism.md
fatal: pathspec 'mechanism.md' did not match any files

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>echo mechanism.md
mechanism.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add mechanism.md
fatal: pathspec 'mechanism.md' did not match any files

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>type nul > mechanism.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git add mechanism.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git commit -m"mechanismbehindall"
[main 9b9af01] mechanismbehindall
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 mechanism.md

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git push
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 279 bytes | 279.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/furqaan-io/git-production-workflows.git
   8b647b6..9b9af01  main -> main

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

C:\Users\user\OneDrive\Desktop\my repos\git-production-workflows>
