From the API point of view implementing command link based task dialog is very simple.
    ```java
    int choice = TaskDialogs.choice( 
       "What do you want to do with your game in\nprogress?", 
       "", 
       1, 
       new CommandLink("Exit and save my game", "Save your game in progress, then exit. " + 
                       "This will\noverwrite any previosely saved games."), 
       new CommandLink("Exit and don't save", "Exit without saving your game. " + 
                       "This is counted\nas a loss in your statistics." ), 
       new CommandLink("Don't exit", "Return to your game progress" )
    );
    ```
This produces the following dialog

![](http://getfile7.posterous.com/getfile/files.posterous.com/import-ljff/vhenfqJgExaqgtHgjnrAJwsfHenHihwiJonJFhhmwGAEwyjblDhobapvdovk/media_httpmcojfileswo_Ebhfe.jpg.scaled500.jpg)

It is possible to pass a custom icon into command link. By default standard “green arrow” icon is shown. All the text in command link obeys overall style rules of the dialog and can be expressed in HTML.

Overall look and feel on Windows tries to closely resemble current Windows standard. Mac OS UI guidelines do not specify anything similar to the command links so framework resorts to the use of standard buttons.

![](http://getfile3.posterous.com/getfile/files.posterous.com/import-ljff/HhxHtydEhpfiyFIErciltnsuygFskAaxgbjFtkawuucwetmAagzvnCqwFGnF/media_httpmcojfileswo_Cvkwk.png.scaled500.png)