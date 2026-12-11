---
title: "Exiftool - Quick Start Guide"
layout: single
---
<br>
<br>
<br>
## Purpose
This guide will walk you through how to use exiftool to view and edit file metadata and then manipulate the files based on the results.


## What is Exiftool?
Exiftool is an open source software created by Phil Harvey to view and manipulate file metadata.
For you techies out there who love new gadgets, this tool is a goldmine. Metadata is embedded in almost every file you touch, but most people don’t realize how much it can reveal.

This guide will walk you through the basics of:
| ----------- | ----------- |
| [Analyzing Images](##analyzing-images) | [Analyzing PDFs and MP4s](##analyzing-pdfs-and-mp4s) |
| [Writing Metadata](##writing-metadata) | [Manipulating Metadata](##manipulating-metadata) |


| Syntax | Description |
| ----------- | ----------- |
| [Analyzing Images](##analyzing-images) | [Analyzing PDFs and MP4s](##analyzing-pdfs-and-mp4s) |
| [Writing Metadata](##writing-metadata) | [Manipulating Metadata](##manipulating-metadata) |



See official website for full documentation and download: [exiftool.org](https://exiftool.org)

| ----------- | ----------- |
| Runs on Windows | ✅ |
| Runs on Mac | ✅ |
| Runs on Linux | ✅ |

Exiftool is a command line tool, so type all of your exiftool commands into your operating system’s terminal.
The most basic use of exiftool is simply exiftool [FILE]. Which will display all the file’s metadata.

Exiftool Example Output








## Analyzing Images
While exiftool can work with many different file types, images are often the most readily available and can contain a lot of metadata. Here are some sample images that contain rich metadata: https://github.com/ianare/exif-samples/tree/master/jpg

Basic exiftool syntax: exiftool [FILE]
Example: exiftool MyImage.jpeg
This will list all the metadata found in that particular image. Some metadata is based on the file’s physical characteristics, like the file size. Others are based on the filesystem’s records, such as when the file was last accessed. 
Generally though, the most important metadata is kept inside the image itself.
Some useful pieces of metadata commonly found in images are:
Camera Model Name
File Modification Date/Time
Date/Time Original
GPS Location
Device Manufacturer

This can reveal much more about the image than simply looking at it. It could reveal who took the image, if it was photo-shopped or AI generated, and sometimes even the precise location and time of where it was taken.

Note:  'File Modification Date/Time' is a filesystem record and reflects when you downloaded the file, not when it was created. ‘Date/Time Original’ shows the actual time the image was first created.



## Analyzing PDFs and MP4s
Basic exiftool syntax: exiftool [FILE]
Example #1: exiftool MyDocument.pdf
Example #2: exiftool MyVideo.mp4
Just like the images in the last section, these two commands will return all metadata in the pdf and mp4 respectively.

Some useful pieces of metadata commonly found in PDF’s are:
Title
Creator
Subject
Page Count
Keywords

And for MP4’s:
X Resolution
Y Resolution
Create Date
Duration
GPS Position

PDFs and MP4s allow for many different tags, so the specific information you’ll find can vary widely. The above tags however, are among the most common.
Writing Metadata
To write a metadata tag: exiftool [TAG]=[VALUE] [FILE]

For example, to manually edit the Modify Date tag:

In this example ‘MyImage.jpg’ now contains the updated tag.
Exiftool always creates a backup of the original by adding ‘_original’ to the end.
So in the above example you would end up with two files: ‘MyImage.jpg’ and ‘MyImage.jpg_original’. This allows you to go back to the original file if you accidentally edit the wrong tag.

To delete a metadata tag simply set the tag equal to nothing exiftool -[TAG]=‘ ’  [FILE] 


Or to wipe all metadata from all tags, use the -all option: exiftool -all=‘ ’ [FILE]


This is especially useful if you want to reduce the amount of information you’re sharing when posting images online or sending them over social media. You probably don’t want to share your exact location in a photo when posting it online.

You can also provide a directory (also called a folder) instead of a file to modify all files in that directory. This saves a lot of time when you’re working with multiple files:

The above example strips every file inside ‘testdirectory’ of all its removable metadata.
Note: You won't be able to change or delete every tag you see. Some information is part of the file itself. Exiftool will not allow this, as changing it would break the file.

## Manipulating Metadata
### Renaming Files Based on Metadata:
Sometimes it may be useful to rename files based on their metadata to make them easier to search through.
Say for example, instead of using the name your camera assigns your image, you want to rename each file based on who took it:
exiftool "-filename<creator" [DIRECTORY]
This will look at each file in [DIRECTORY], read the contents of the tag 'creator', and write it to the tag 'filename' which effectively changes the name. The '<' between "-filename<creator" tells exiftool to copy the contents of ‘creator’ to filename.
Of course, changing the filename based on the creator is just one example. ‘Creator’ can be substituted with any other tag as well.

Note: tag names are not case sensitive, so "-filename<creator" will work just as well as
"-Filename<Creator"

### Moving Files Based on Metadata:
When moving files with exiftool there are three specifiers you must know:
%d represents the file's directory
%f represents the file's name
%e represents the file's extension (.png, .jpg, .pdf, etc)

This can be used to easily organize files into different directories based on file extension.
exiftool -directory=%e [DIRECTORY]
This command tells exiftool to go through each file in [DIRECTORY], read the file's extension, create a directory with the same name, and then move the file into it. For example 'image.jpg' would create a directory named 'jpg' with 'image.jpg' inside. If the directory already exists, it simply adds the file to the directory instead of trying to overwrite it.


To sort files by date and time:
exiftool -d %y-%m-%d -directory<datetimeoriginal [DIRECTORY]
The -d options lets you specify what date format you want to use. In this example we are using year-month-day as defined by our %y-%m-%d. 
This runs through each file in [DIRECTORY], reads the file's flag 'date time original' and uses that as the directory name.


## Additional Resources
Exiftool is actively maintained and provides the official documentation at [exiftool.org.](https://exiftool.org)
See also:
Installing
Tag Names
Resources
FAQ

Many websites remove metadata from files you upload so that other users can’t access it. However, storage services like google drive are meant to store data as is. This means if you share access to your drive, other people will be able to see your metadata.
For those of you concerned about privacy or the website itself gathering or selling your information, simply removing the metadata yourself before uploading is the safest option.
