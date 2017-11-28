# Config the external directory link unlink tool
By default, the distribution comes with a tools directory which contains the hard link unlink tool. Put it under [your user home]/rdpro/tools for MacOS. For Windows, the default location is C:/bin/rdpro/tools/linkd.exe.  If you want a different location different location for the unlink tools, config it through the [your user home]/rdpro.properties file. 
An example content of the property file:
* windows: default_linkd_path = "C:/bin/rdpro/tools/linkd.exe" ;
> pathToUnlinkDirExecutable=s:/bin/rdpro/tools/linkd.exe
* Mac: default_mac_hunlink_path = System.getProperty("user.home")+ "/bin/rdpro/tools/hunlink" ;

# Symbolic and Hard Links
* On Mac, I use the shipped hlink under tools to make the hard link. Symbolic links can be made by "ln -s" command. 
* On Windows, the linkd tool shipped under tools is used to make the hard link. while soft links can be made using  
>  MKLINK [/D] Link Target". 

You have to elevate the privileged through. see https://stackoverflow.com/questions/23217460/how-to-create-soft-symbolic-link-using-java-nio-files


# Road Map
* Enhance to remove empty directories under the root only. This tool will become like a "Empty Directory Removal" tool. 
* Provide a "All" option when prompted to confirm removing a directory or file in the popup dialog. 
