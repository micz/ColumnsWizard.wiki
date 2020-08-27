# How to test a Custom Column with Header editor

## Step 1
Put a single email in a mail folder, with a custom column filled with a value.

![image](https://user-images.githubusercontent.com/61795/91492635-422a9400-e8b6-11ea-8ce2-3c3a537cadc7.png)

To put a value in the custom column, use the CW editor.

## Step 2
Close Thunderbird and open the filesystem directory in which is stored the mailbox folder.

![image](https://user-images.githubusercontent.com/61795/91492990-de549b00-e8b6-11ea-8a6c-3cbcff4b7ede.png)

## Step 3
Open the mailbox file with a text editor, and search (NOT case sensitive) for the header string. In this example it's "test57".

![image](https://user-images.githubusercontent.com/61795/91493146-24a9fa00-e8b7-11ea-8d71-7bc5a0169242.png)

## Step 4
Modify the header value or the header tag as you wish (in this example the tag has been written with some capitol letters)

## Step 5
Force Thunderbird to rebuild the index, deleting the global-messages-db.sqlite file in your Thunderbird Profile filesystem directory.

## Step 6
Open Thunderbird and check che custom column for your message.