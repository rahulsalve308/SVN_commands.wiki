Welcome to the SVN_commands wiki!

here are some useful svn commands


Commit multiple files at once

	$ svn changelist my-changelist mydir/dir1/file1.c mydir/dir2/myfile1.h
	$ svn changelist my-changelist mydir/dir3/myfile3.c etc.
	... (add all the files you want to commit together at your own rate)
	$ svn commit -m "log msg" --changelist my-changelist


check changed file 

	svn status

difference between current version and previous version of any file

	svn diff <file_name>
	
commit one file 

	svn commit -m "log msg" <File_name>