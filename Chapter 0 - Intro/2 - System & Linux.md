# Linux & Infrastructure Foundations 💻💾

Linux is the foundation of modern infrastructure, servers, cloud platforms, containers, and distributed systems.

Understanding Linux fundamentals helps engineers troubleshoot systems, manage resources, automate operations, and understand how modern platforms work internally.

---

### ⏳ Timeline

Estimated Duration: 2 Days

Linux & Infrastructure Core Concepts:

* Linux Architecture & Kernel Basics
* File Systems & Inodes
* Processes, Daemons & Privileges
* System Initialization (systemd)
* cgroups & namespaces
* Root File System & Mounting
* Basic GNU/Linux Utilities
* Vim & Nano Basics

---

### 📚 Resources

* [Linux Journey](https://linuxjourney.com/?utm_source=chatgpt.com)
* [The Linux Documentation Project](https://tldp.org/?utm_source=chatgpt.com)
* [systemd Documentation](https://systemd.io/?utm_source=chatgpt.com)
* [GNU Core Utilities Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html?utm_source=chatgpt.com)
* [Vim Documentation](https://www.vim.org/docs.php?utm_source=chatgpt.com)
* [Intro to OS mini book](https://fantastic-couscous-vjv74gqjj9w2wq74.github.dev/)

---

# Linux & Infrastructure Core Concepts

### ❓ Guide Questions



1. **What are the layers of an operating system, and how do they interact with each other?**  
  * The hardware, kernel, system services, and user-space layers

hardware: זה כל הדברים הפיזיים שקשורים למחשב שלי - כמו CPU וזיכרון וכו’  
Kernel: הקרנל הוא ליבת המערכת והוא ממלא שתי תפקידים התפקיד הראשון הוא שהוא מתפעל את כל הפעולות של החומרה כמו הפעלת הCPU טעינה ומחיקה וכו מהזיכרון ועוד פעולות שונות  
וגם הוא מתפקד כמחבר בין החומרה לתוכנה.  
User-Space: זה הסביבה שבה היוזר ניגש למערכת דרך שורת הפקודה או תוכנות שונות.  
system services:אלו תהליכים או מישמות שרצות ברקע והן מנהלות דברים שרצים ברקע ללא הוראה ישירה של היוזר או התוכנה 

   Explain:

   * How these layers work together to provide a complete operating system  
כשיוזר נכנס למחשב או נכנס ליוזר ספייס ששם הוא רואה את השל ואת האפליקציות השונות שלו  
בוא נגיד והוא רוצה לשמור קובץ אז הוא בעצם מדבר עם האפליקציה שהיא הGUI של הדסקטופ שלו והיא עכשיו תגיד לקרנל שהוא לחץ על לשמור קובץ וזה בעצם יעבור המרה מהפקודות של הכפתורים בגוי סיסטם קאלס ומשם הקרנל מעביר את הסיסטמ קולס ישירות לחומרה.  
ככה כל שלבים 

   * What the kernel does and why it is the core of the OS  
הוא בעצם מקבל את ההוראות שיוזר העביר מהיוזר ספייס והוא ממיר אותם לקריאות מערכת שהחומרה יכולה להבין ומבצע את הפעולות האלו ובמידת הצורך הוא מעביר פקודות או מידע חזרה ליוזר ספייס.  
הוא בעצם מנהל את כל התקשורת בין היוזר לחומרה וגם מנהל את רכיבי החומרה בפני עצמם.

   * The difference between system services and applications  
אפליקציה היא בעצם ממשק שבו המשתמש יכול לבצע פעולות שיומרו לקריאות מערכת שהקרנל יבצע 
שירותי מערכת זה דברים שהם מאחורי הקלעים ולאוו דווקא תלויים בפעולות ספציפיות של משתמש.

   * The role of kernel modules and device drivers
     קרנל מודול זה בעצם קוד שאני יכול לטעון לקרנל כדי להוסיף לו פונקציונליות חדשה (למשל תמיכה בחומרה חדשה וכו)
     דרייבר זה בעצם המתרגם בין הקרנל לבין החומרה הוא לוקח את הפקודות שהקרנל מבקש ומתרגם אותם עבור החומרה ל"שפה" שהוא מבין.

2. **How do processes and daemons work in Linux, and how do threads fit into this model?**
   Explain:

   * Processes vs daemons  
תהליך זו משימה שרצה לרוב בבקגראונד אבל לא חייב ומבצעת דברים מסויימים.  
דיימון לעומת זאת זה תהליך שמטרתו לפקח על התהליכים האחרים או לספק פונקציונליות מסויימת לתהליכים האחרים.

   * Process lifecycle and basic process attributes such as PID and PPID  
מחזור החיים של תהליך הוא בהתחלה רץ ואז הוא יכול להיות במצב עצור שהוא שהוא כרעג לא רץ  
יש מצב “מחכה” שזה מצב שהוא מחכה לפעולה של היוזר או להחזרה של הקרנל וכו  
ויש מצב זומבי שזה בעצם שהרגנו אותו אבל לא שחררנו את הנתונים שלו ואז הוא נחשב זומבי  
PID זה תעודת הזהות של התהליך PPID זה תעודת הזהות של האבא של התהליך.

   * Privileges, the root user, and why permissions matter  
משתמש השורש הוא בעצם המערכת ויש לו הרשאות בלתי מוגבלות  
פריבלגיה זה כשנותנים למשתמש יותר הרשאות ממשתמש הבסיס.  
ניהול הרשאות זה חשוב כי לפעמים אנחנו רוצים לתת גישה למישהו לסרביס מסוים אבל אנחנו לא רוצים שיהיה לו גישה לעוד דברים במערכת או אפילו רק לקרוא קובץ ולא לכתוב לקובץ.  
  

   * Threads and how they differ from processes  
פרוסס הוא עצמאי יש לו זיכרון משלו וכוח עיבוד משלו.  
טרד הוא רץ על משימה ספציפית לבד אבל הוא חלק קטן מתהליך גדול שיש לו אותו כוח חישוב ואותו זיכרון

   * Signals such as `SIGTERM`, `SIGKILL`, and `SIGHUP`  
SIGTERM זה סימן שבעצם מבקש בצורה מנומסת ונחמדה מהתהליך להרוג את עצמו  
SIGHUP הוא בעצם אומר למערכת להעלות מחדש את התהליך ולמחוק את הקודם.  
SIGKILL זה אותו הדבר כמו SIGTERM אבל הוא מכריח את התהליך להיסגר בשונה בסיגטרם שמבקש בנחמדות והתהליך יכול להגיד לו לא.

   * How to inspect processes with `ps`, `top`, `htop`, and `pstree`  
PS זה מראה את כל התהליכים שרצים עכשיו בSHEL סשן הנוכחי

TOP מראה טבלה שמתעדכנת באופן מתמשך שמראה את כל התהליכים שרצים אבל גם את המצב של רכיבי המערכת כגון זכרון CPU וכו  
HTOP זו אותה פקודה כמוח TOP אבל היא אינטראקטיבית ואתה יכול לבחור מה להראות והיא יותר יוזר פרנדלי.  
PSTREEמראה את כל התהליכים אבל בצורה של עץ ככה אפשר לראות בקלות יותר מי האבא של מי וכו 

   * How services are started and managed with `systemd` and `systemctl`
`systemd` זה בעצם מנהל השירותים של לינוקס והוא מנהל את כל התהליכים 
את האתחול של מחשב והמשאבים בהפעלה וגם בזמן ריצה.
יש לו PID =1 והוא בעצם כמו פריימוורק לנהל את כל התהליכים.
`systemctl` זה בעצם הכלי המרכזי שאיתו `systemd` מנהל את כל התהליכים 
זה שולח סיגנלס (הוראות) לכל התהליכים ומנהל אותם 
דוגמאות להוראות שהוא יכול לתת - start, stop, enable, disable, status

3. **How does Linux isolate workloads and control resources?**
   Explain:

   * cgroups and namespaces
	  [[סיכום חפיפה - פרק 1#NameSpace|NameSpace]] זה בעצם מרחב שבו אני יכול לבודד כמה תהליכים ובו הם יוכלו לראות רק משאבים או חומרות שאני אגדיר להם והם לא ידעו בכלל שהדבר האחר קיים.

	[[סיכום חפיפה - פרק 1#CGroups|CGroups]] -  - זה בעצם נותן לי דרך לאפשר בידוד של תהליכים מסוימים כדי להגביל אותם בשימוש במשאבים.

   * CPU, memory, and I/O isolation
   שולטים ומבודדים את המשאבים האלו על ידי CGROUPS 

   * Why containers rely on these mechanisms
   בגלל שזה נותן דרך לגרום לקונטיירנים לרוץ על אותו השרת אבל על ידי הניימספייס לא לראות את אתום הדברים והCGROUP מגביל את השימוש במשאבים כי שקונטיינר אחד לא יאכל את כל המשאבים.
   
   * Practical examples such as `systemd-run --scope`, `unshare`, and `nsenter`
systemd-run --scope זה בעצם פקודה שיוצרת סקופ של סיגרופ חדש אבל מי שמפעיל אותו זה לא הSYSTEMD אלא מישהו אחר 
`unshare` - יוצר מרחב שמי חדש ומריץ בו את התכנית שמצורפת.
`nsenter` - זו פקודה שנכנסת למרחב שמי ספציפי ומריצה שם את התוכנית המצורפת 

   * Network namespaces and virtual interfaces
מרחב שמות רשתי הוא נותן לי בידוד בין הרכיבים והמידע שקשור לשמות (פורטים, פרוטוקולים וכו)
virtual interfaces - בעצם במרחב שמות רגיל הממשקים של הרשת הם בעצם רכיבים פיזים כגון ראוטרים וכו 
כאן זה בעצם ממשקים שהם מקושרים לממשקים אחרים.
   * Resource monitoring and troubleshooting basics
   שבי אמר שפשוט לציין כמה פקודות שימושיות -
   NETSTAT
   PS
   DF
   DU
   TOP
   
4. **What are the different types of filesystems, and how do they differ? Then focus on Linux filesystems for a deeper understanding.**
אני אציין שתי מערכות קבצים עם הבדל משמעותי אחד בינהם - 
FAT VS UFS 
FAT זה של מייקרוסופט וזה משמש את המערכת של ווינדוס 
UFS זה של מערכות יוניקס 
וההבדל הוא שבUFS יש מנגנון שנקרא ג'ורנלינג שהוא גורם לזה שבמהלך העברת קובץ ממקום למקום אם החשמל נכבה באמצע אז זה לא יפגע בתהליך. (בקצרה...)

המערכת שרוב ההפצות של לינוקס משתמשות זה EXT4 אבל הן תומכות גם בגרסאות 2-3 של EXT 

   Explain filesystem types across operating systems:

   * Common filesystem types and their use cases
   * הסברתי למעלה על FAT ועל UFS ועל מה כל אחד משמשת...

   * How different operating systems organize files and directories
   יש כמה דוגמאות - 
   - ****Single-Level Directory:**** In this, a single directory is maintained for all the users. 
- ****Two-Level Directory:**** In this separate directories for each user is maintained. 
- ****Tree-Structured Directory:**** The directory is maintained in the form of a tree. Searching is efficient and also there is grouping capability. We have absolute or relative path name for a file.

   Then dive deep into Linux filesystems:

   * How Linux filesystems work in practice
זה בתבנית של עץ שיש ROOT וממנו יוצאים כל התיקיות. גם בלינוקס זה עובד שכל דבר במערכת הוא קובץ - תהליכים, משתמשים, פקודות וכו'
לכן אתה יכו לגשת לכל דבר כביכול בתור קובץ
דוגמאות - /PROC וגם /SYS 

   * Inodes, directory entries, and why metadata matters
   
inode זה בעצם משהו שמקושר לקובץ מסויים והוא מכיל את כל המטהדאטה הרלוונטי על הקובץ
דירקטורי זה בעצם טבלה של כל הקבצים (לפי המיקום וכו) ומה המספר INODE של כל קובץ.
מטה דאטה זה חשוב כי זה נותן לנו לדעת עוד פרטים על הקובץ.
   * Root filesystem (`/`), mount points, and `/etc/fstab`
תיקית הרוט זה האבא של כלללל התיקיות בכל מערכת ההפעלה.
mount points זה כמו דלת שנותנת לי לגשת לקבצים שהם נמצאים במערכת קבצים אחרת.
`/etc/fstab` - זה קובץ הקונפיגורציה שאומר למערכת הקבצים איזה מאונטים יש לנו ואיזה מערכות קבצים להשתמש וכו 
   * Linux filesystem examples such as `ext4`, `xfs`, `btrfs`, `tmpfs`, and `vfat`

   * Permissions, ownership, and the Linux permission model (`rwx` for user/group/others)
rwx מסמל קראה - כתיבה- ביצוע 
ולפי האם זה 0/1 אנחנו יכולים לדעת האם לקבוצה מסויימת או ליוזר מסויים מותר לעשות את אחד מהשלושה
בעלות זה בא לסמל מי אחראי על הקובץ ומי יכול להגדיר את ההרשאות.
   * Special permissions such as the sticky bit, setuid, and setgid
SETUID AND SETGID זה בעצם מריץ את הקובץעם הרשאות של היוזר (UID) או הקבוצה (GID) 
STICKY BIT זה אומר לנו מי יכול למחוק את הקובץ הזה
   * Basic commands such as `mount`, `df`, `stat`, `chmod`, and `chown`
DF זה דיסק פרי זה אומר כמה מקום פנוי יש בדיסק
chmode זה להחליף מוד בין הבעלים/קבוצה/אחר 
STAT מראה את הסטטיסטיקות והפרטים על קובץ מסוים (למשל את מה שיש בINODE)
CHOWN זה להחליף אוונר שיפ
מחבר מכשירי זיכרון או דירקטוריסס למאונטפוינטס.
  

5. **What are the essential Linux commands for everyday system management and basic navigation?**
MDKIR ,MV,CAT, LS, PWD ,ECHO, DF,CD 
  *איתי שבי אמר להסביר רק את הפקודות והדברים המסובכים יותר...*
   Explain and demonstrate basic usage of:

   * Navigation and file handling: `ls`, `cd`, `pwd`, `mkdir`, `cp`, `mv`, `rm`, `touch`, `cat`

   * Viewing and searching files: `head`, `tail`, `grep`, `sed`, `awk`, `sort`, `uniq`
     head - מדפיס את החלק העליון של הקובץ
     tail - מדפיס את החלק האחרון של הקובץ
     grep - נותן לי לעשות פעולות חיפוש בתוך קבצים ולמצוא פטרנים
     sed- סט של פקודות שנותנות לי לערוך קבצים ולערוך אותם בטרמינל
     awk- נותן לי לנתח למיין ולסנן מידע בתוך קבצים 
     sort - ממין קבצים 
     uniq - עוזר למצוא למחוק שורות כפולות במידע שנכנס או בקבצים 

   * System administration basics: `systemctl`, `journalctl`, `ps`, `top`, `df`, `du`
     `systemctl` - זה בעצם הכלי המרכזי שאיתו `systemd` מנהל את כל התהליכים 
זה שולח סיגנלס (הוראות) לכל התהליכים ומנהל אותם 
דוגמאות להוראות שהוא יכול לתת - start, stop, enable, disable, status
`journalctl` - נותן דרך נוחה ומסודרת לצפות ולנהל לוגים של המערכת 
ps - מראה לנו את התהליכים שקיימים במערכת או תהליך ספציפי אם אנחנו שמים ID 
top - זה מראה טבלה שמתעדכנת כל הזמן על התהליכים שקיימים והמשאבים שםה משתמשים בו...
df - זה נותן לי מידע על הדיסק כמו כמה בטוטאל מקום יש לי וכמה אני משתמש עכשיו 
du -מראה לי את השימוש בדיסק של דירטוקריז ספציפיים וככה אני מיכול לגלות אם יש קבצים גדולים  מידי או מקומות בעיתיים

   * File transfer and remote access: `ssh`, `scp`, `rsync`, `curl`
scp - נותן לי להעביר קבצים בצורה מאובטחת על SSH 
rsync - זה מנגנון שנותן לי לסנכרן את המידע והקבצים שלי בין שתי HOSTS שהם REMOTE 
curl - מעביר מידע בין מערכת לשרת שמשתמשים בפרוטוקולי תקשורת שונים.
   * Package management basics with `apt`, `yum`, or `dnf`
     הקונספט של מנהל חבילות הוא לא שונה בין לינוקס לווינדוס השוני הוא רק באיזה מנהל חבילות ההפצה משתמשת והאם הוא LOW/HIGH לבל.
     בעיקרון מה שמנהל חבילות עושה הוא מוריד את החבילות שנאחנו צריכים (זה יכול להיות חבילת הרחבה או אפילו אפליקציה עצמה) וגם דואג לעשות להם עדכונים וגם מטפל במחיקות שלהם
     הפקודות שמוזכרות כאן בשאלה הן פקודות התקנה של מנהלי החבילות השונים. 
     

   * Basic shell concepts such as piping, redirection, environment variables, and simple scripting
piping - נותן לי דרך שפקודה מסויימת האאוטפוט שלה יעבור להיות האינפוט או ארגומנט בפקודה הבאה ועושים את זה על ידי | יש לזה שימושים יותר נרחבים אבל כן
redirection - זה כמו פיפינג אבל יותר ספציפי וזה רק ארגומנט כביכול 
משתני סביבה - זה זוגות של מפתח וערך שהם מאחסנים את הערכי קונפיגורציה ופרטים חשובים על המערכת והם מחליטים כל מיני דברים.
סימפל סקריפטינג- זה בעצם אומר שאנחנו יכולים להריץ קוד ישר בטרמינל ולא צריך IDE בשביל זה.
   * Text editing basics: compare `vim` and `nano`, including when to use each one
     
     שתיהם עורכי טקסט ישירות בטרמינל 
     הם פחות או יותר אותו הדבר אבל NANO הוא הרבה יותר אינטרקטיבי וידידותי למשתמש...(לדעתי)
     VIM יותר לאנשים שממש משתמשים בזה הרבה  כי קל לקסטם אותו 
     

טוב אז המקרה שלי היא כזה - מגיע לקוח ואומר ששרת מסויים נהיה נורא איטי ולא מצליחים להבין למה.
אז יש המון דברים שאני יכול לעשות, קודם כל אני אבדוק את הTOP כדי לבדוק את המצב של הדיסק והCPU(אפשר גם HTOP)
ואז ננסה לאתר תהליך שמשתמש בהרבה משאבים באופן חריג.
נוכל גם לבדוק את המצב של I/O בדיסק על ידי IOSTAT או לבדוק מה מצב הזיכרון בדיסק על ידי DF וכו'
וגם נלך ללוגים ונבדוק שם האם יש שם ERRORS או משהו אחר שונה בנוף וכנראה אחרי שנסתכל על כל אלו נוכל לאתר את המקור שבגללו 


### שאלות סקילה לינוקס 

#### שאלה חדשה - 
אם הקרנל מגדיר cgroups בדיפולט או עושה את זה בגלל פעולה של היוזר ?
הקרנל לא מגדיר את הcgroup בעצמו אלא היוזר מגדיר בעצמו את הCGROUP לפי מה שהוא רוצה וצריך


1. מה מחבר בין שכבת האפליקציה לבין שכבת הקרנל
   ספריות מערכת וקריאות מערכת
2. מה מבנה הנתונים שלינוקס משתמש בו?
   לפי מה שראיתי באינטרנט הוא משתמש בעצים (אהיה כנה ואגיד שלא ממש הבנתי את זה אבל זה מה שראיתי.)
3. למה אפשר להרים מערכת הפעלה ללא מערכת הקבצים ?
   אם הנתונים נשמרים במקומות אחרים כמו למשל ישר לזיכרון וכו
4. האם הקרנל מגדיר את הCGROUP או שזה רק אם היוזר מגדיר ?
   
5. דיימון מול תהליך מול שירות 
#### תשובה חדשה -
תהליך זה ישות שמוגדרת על ידי הלינוקס קרנל. הקרנל לתהליך יש מבנה של תכונות שהקרנל שולט בהם ומנטר אותם והוא יכול להקצות לתהליך זמן CPU וככה לבצע דברים.
סרויס זה שם שנתנו לתהליך שהוא מבצע דברים לא כתוצאה מאינטרקציה עם היוזר.
דיימון זה תהליך שרץ ברקע ומבצע משימות סצפיפיות עבור המערכת בדרך כלל דיימונים מתחילים כשהמערכת מתחילה והם שייכים ליוזר רוט ורק הוא יכול לעצור אותם.
דוגמאות -
1. דוגמה לדיימון זה - sendmail
2. דוגמה לסרויס - NGINX זה דוגמה לסרויס וגם SSHD זה דוגמה לסרויס
3. לא ממש הבנתי מה זה אומר דוגמה לתהליך אבל פשוט הרצתי ps וראיתי שיש תהליך שהוא bash אז אני מניח שזה דוגמה לתהליך  
#### תשובה ישנה -
תהליך זו משימה שרצה לרוב בבקגראונד אבל לא חייב ומבצעת דברים מסויימים.  
דיימון לעומת זאת זה תהליך שמטרתו לפקח על התהליכים האחרים או לספק פונקציונליות מסויימת לתהליכים האחרים.
שירות זה תכנית שעונה לבקשות של תוכניות אחרות.
6. 2 שירותים שימושיים 
   SSHD AND HTTPD
7. מה זה NFS
   זה מערכת קבצים שעובדת בצורה כזאת שאין רכיב פיזי (זיכרון) שאליו ניגשים אלא יש שרת שהוא בעצם משתמש כזכרון ובכל פעולה אני עובד מול השרת. 
   זה נותן לי יתרון שכמה אנשים יכולים להשתמש באותה מערכת קבצים.
8. מה הפקודה לנתינת הרשאות ומה הפקודה לראות איזה הרשאות יש לי ?
   כדי לתת או להוריד הרשאות אני אשתמש בchmode וכדי לראות הרשאות של קובץ מסויים - אני אשתמש ב ls -i /path  
9. מה זה סטיקי ביט (רק להעמיק טיפה)
#### תשובה חדשה
הסטיקי ביט זה בעם משהו שנותן לנו להגן על תיקיות. למשל אם יש לי יקיה במערכת שהיא יחסית משותפת לכולם והרבה אנשים יכולים לכתוב אליה אז אני לא רוצה שאנשים יוכלו למחוק או לשנות שמות של קבצים 
ולזה נועד הסטיקי ביט, אם אני מפעיל את הסטיקי ביט זה בעצם עושה שכל מי שינסה למחוק או לשנות קבצים מהתיקיה הזאת הוא לא יוכל לעשות את זה (חוץ מהיוזר שהוא הבעלים וכמובן הרוט)
### .
10. האם היוזר רוט הוא בקרנל ספייס
    לא. הוא חיי ביוזר ספייס.
11. מה נמנע ממני לעשות אם אני לא בקרנל ספייס
    כשאני ביוזר ספייס אני לא יכול לשנות זיכרון שהוא לא שלי כמו של תוכניות אחרות או של מערכת ההפעלה עצמה. אני לא יכול לגשת ישירות לחומרה ולבקש ממנה משהו. הכול עובר דרך הקרנל ספייס שהוא מגן על הדברים ובודק את הדברים.
12. 2 סוגים של מאונטים
    יש מאונט פיזי ויש מאונט וירטואלי
13. של מול באש
    shell זה קטגוריה כללית שהיא בעצם סוג של שכבה בערכת ההפעלה שהיא בין האפליקציה לקרנל והיא יכולה לתרגם טקסט ופקודות ישירות לקרנל 
    bash זה סוג ספציפי של shell שהוא הכי נפוץ בהפצות של לינוקס הוא נותן עוד פיצ'רים כמו שמירת זיכרון וגם השלמה באמצעות TAB 
14. מה זה סוואפ והאם זה פוגע בביצועים ?
    סוואפ זה מנגנון פייגינג שבעצם כאשר נגמר המקום בRAM אז הוא לוקח את כמה עמודים מהRAM (לפי אלגוריתם מוסכם מראש) ומעביר אותם לאזור שהוא הקצה בזיכרון שנקרא SWAP SPACE ואז מתפנה מקום בRAM ואפשר להכניס לשם עוד תהליכים
    זה פוגע בביצועים כי בסוף לוציא משהו מהדיסק ולהכניס אותו לRAM ואז לקרוא אותו מהRAM זה פחות מהיר מלהוציא מידע ישר מהRAM 
    זה כן נותן יתרונות מסויימים כמו מולטיטסקינג וגם יש כביכול יותר זכרון בRAM 



6. **Bonus Question:** Choose a Linux topic from this chapter that interests you most, research it deeply, and explain how an application request becomes a kernel action and translates back to an application response.

   Possible topics to explore:
   * Filesystems and I/O operations
   * Process management and scheduling
   * Memory management and virtual memory
   * Networking and network stacks
   * Security and permission models
   * cgroups and resource isolation
   
   For your chosen topic, explain:
   * The layers involved from application to kernel and back
   * How system calls bridge user-space and kernel-space
   * The role of interrupts, context switches, and scheduling
   * Real examples using tools like `strace`, `ltrace`, or `perf` to trace the flow
   * Why this interaction pattern matters for system performance and reliability


     
---
> ⚠️ The lab should be done after answering the Guide Questions

### Free Hands-On Lab 🧪

https://overthewire.org/wargames/bandit/bandit0.html
---
### 🔄 Alternatives

Assignment: Describe a real-world Linux troubleshooting scenario:

* Investigate a slow or unresponsive server
* Diagnose a service that fails to start
* Explain how you would inspect logs, processes, and resource usage

Deliverable:

* 1 paragraph describing the issue
* 1 paragraph explaining your step-by-step troubleshooting approach

---

### 🎯 User Story & Scenario

Assignment: Describe a simple real-world Linux administration scenario.

Possible examples:

* Investigating disk usage on a server
* Restarting a failed service
* Troubleshooting a full filesystem
* Managing permissions for an application

Deliverable:

* 2 paragraphs describing the issue and solution approach

