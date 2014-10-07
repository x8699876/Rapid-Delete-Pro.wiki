# What is RdPro

* It is fast because it uses multiple thread to do the job. It is much faster than rm as I've tested. 
* It does not have problems in removing files directory and files with long names and which buried very deep in the directory structure. 


Install:
--------------
upzip and put the files in a directory on the path. 

# How to run
open the console and go to the directory which you want to purge.
on windows: run rdpro.exe  or rdpro.bat
on unix(linux):  run rdpro.sh


# rdpro -h for help
`RdPro  - A Powerful Recursive Directory Delete Utility (v0.9 build 203 MHISoft Oct 2014, Tony Xue)`
`Usages:`
         `rdpro [option] path-to-search [target-dir]`
          `path-to-search  root path to search, default to the current dir.`
         `-d/-dir specify the target dir`
         `-f force delete`
         `-i interactive`
         `-v verbose mode`
         `-w number of worker threads`
`Examples:`
        `Remove everything under a dir: rdpro c:\mytempfiles`
        `Remove all directories that matches a specified name recursively:`
                `rdpro -d target s:\projects`
                `rdpro s:\projects target`
        `Remove files matches a pattern recursively: rdpro s:\projects -d target *.war`


# Examples:

*force delete the target directories


> S:\src\6.3-trunk>rdpro target -f
> Start to delete all the directories named "target" under "S:\src\6.3-trunk".
> There is no way to undelete, please confirm? (y/n or h for help)y
> working|
> Done in 10 seconds.
> Dir Removed:3944, Files removed:28690


* purge a old big directory

S:\src\b1210-trunk>rdpro

> ``> Start to delete everything under "S:\src\b1210-trunk" (y/n or h for help)?y``
> ``>  *Warning* There is no way to undelete. Confirm again (y/n or h for help)?y``
> ``> working.``
> ``> Confirm to delete file:S:\src\b1210-trunk\.externals(y/n/all)?dfd``
> ``>         response "dfd" not recognized. input again:all``
> ``> -``
> ``> Done in 29 seconds.``
> ``> Dir Removed:14285, Files removed:84409``


If somehow it leaves some empty directory after running it, make sure they are locked and run it again. 


Disclaimer:
        Deleted files does not go to recycle bean and can't be recovered.
        The author is not responsible for any lost of files or damage incurred by running this utility.