#Installation
To install this script, there really are just two ways you can go about it. The first way is to create a folder on your ADFS server, put this script in there along with any images that you want to use. The second way is an extension on the last that I will be referring to as Themed Folders from now on. You create the base folder with the base images in there as you did with the first way, then you create additional folders that have a theme to them, so for example if you want to run Christmas themed images around Christmas you might create a folder called 'Christmas' and put those Christmas themed images in there. 


#Configuration
All configuration elements are at the top of the script.
##File Filter
The file filter parameter is an optional parameter that is used to filter out the files that are returned by the script. 
If you only want to use .png files for example, you could put *.png in there. 

##Not Using a CSV File(default):
The script will try and load the specified file, if it fails to find the file, or the file was never specified, it will just use its default behavior which is to look for images according to the FileFilter in the running directory of the script.

##Using a CSV File(Themed Folders):
Optional
The CSV File can be used to specify folders where you might have themed backgrounds. For example: if you have Christmas themed backgrounds and want
to show them between Nov and Dec and Easter themed backgrounds or, <insert country> day, what ever. You can specify as many folders as you like, 
you can even specify folders that have overlapping date ranges. If you do have folders that overlap, one folder is chosen at random.

