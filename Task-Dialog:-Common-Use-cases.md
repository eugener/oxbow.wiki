### Common Use Cases
Common uses cases are covered by `TaskDialogs` class. It's usage is trivial and can be illustrated by the following code
    ```java
    TaskDialogs.inform( "You've won!", "The game is over with the 15:3 score");
    TaskDialogs.isConfirmed( "Are you sure you want to quit?", "Please do not quit yet!");
    int choice = TaskDialogs.radioChoice("You've got selection to make", "Go ahead", 1, "Yes", "No", "May be" );
    try {
       new BigDecimal("seven");
    } catch( Throwable ex ) {
       TaskDialogs.showException(ex);
    }
    ```
It produces following set of dialogs:

![d1](http://mcoj.files.wordpress.com/2010/03/taskdialog-info.jpg)
![](http://mcoj.files.wordpress.com/2010/03/taskdialog-warn.jpg?w=331&h=191)
![](http://mcoj.files.wordpress.com/2010/03/taskdialog-radiochoice.jpg?w=337&h=266)
![](http://mcoj.files.wordpress.com/2010/03/taskdialog-showexception.jpg?w=502&h=268)