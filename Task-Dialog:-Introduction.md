Task Dialog project aims to create a trivial Task Dialog API for Swing as described at http://msdn.microsoft.com/en-us/library/aa511268.aspx. 

The goals are:
* provide Look and Feel independent UI.
* conform as much as possible to local OS standards when using system LAF

Task Dialog API is deliberately made to be very simple, so it wouldn't clutter your business logic. It has i18n support and is carefully designed to work great with any look and feel out of the box. 

NOTE:The library has only one dependency: `MigLayout v3.7.2`. Nothing has to be done if you use Maven to build the project, otherwise `MigLayout` library can be downloaded from http://www.migcalendar.com/miglayout/versions/ http://www.migcalendar.com/miglayout/versions/

Task dialog has three major areas: message, details and footer. 

### Message Area
Following properties are part of message area:

 * title
 * icon (optional. Any icon can be added. Set of standard icons is supplied)
 * instruction (optional. Automatically converted to html so text can be re-flowed)
 * text (optional. Automatically converted to html so text can be re-flowed)
 * fixed component (optional.)

### Details Area
Details (see `TaskDialog.Details` interface) are optional and only used if you'd like to have an expandable detials section on your dialog. In this case you can supply the following information:
 * collapsed label text (optional)
 * expanded label text (optional)
 * expansion state (optional)
 * expandable component (this trigger details visibility)

### Footer Area
Footer (see `TaskDialog.Footer` interface) is optional and it's elements can be used when information cannot be presented nicely anywhere else on the dialog. Footer include following properties:
* icon
* checkbox text (optional. if set check box will show up)
* checkbox selected (optional)
* text (optional. if set text will show up)

### Some examples
![Task Dialog 1](http://mcoj.files.wordpress.com/2010/02/taskdialog-footer.jpg?w=532&h=249)
![Task Dialog 2](http://mcoj.files.wordpress.com/2010/02/taskdialog-nimbus.jpg?w=485&h=270)
![Task Dialog 3](http://mcoj.files.wordpress.com/2010/03/taskdialog-mac2.png?w=444&h=343)
![Task Dialog 4](http://mcoj.files.wordpress.com/2010/03/taskdialog-showexception.jpg?w=502&h=268)

![Task Dialog 5](http://mcoj.files.wordpress.com/2010/04/taskdialog-commandlinkwin1.jpg?w=397&h=341)
