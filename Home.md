# Welcome to the GO-Group-Web-App wiki!

##Downloads before use of application:

1. You'll need to type "go get github.com/gorilla/mux" into Cmder to before using the app (without the quotations obviously)
2. You'll need to type "github.com/gorilla/securecookie" into Cmder to before using the app
3. You'll need to type "database/sql" need to type "database/sql" into cmder to use sql
4. You'll need to type "github.com/go-sql-driver/mysql" into terminal (such as cmdr) to use myswl
5. You'll need to type "golang.org/x/crypto/bcrypt" into cmder to use encrypt/decrypt of passwords
![goGet](https://almahdali9.files.wordpress.com/2014/10/7.jpg?w=705)

## Using the App:
1. First you are greeted with 2 buttons: **Sign up** and **Login**.
2. Once you "Sign up" with your Username and Password these credentials will be inserted into a Database.
3. You can then go ahead and enter these credentials into the Login section and be logged into the website.
4. Once logged in you will find a textbox with a placeholder saying "your name here" which will write back as a string whatever you type into the textbox.
5. There are 3 main features of the app; A **Joblist drop-down list**, **Hours-Worked drop-down list** and an **Additional information** textbox.
6. When a value is chosen within the two drop-down lists a calculation will be done to see how much that worker should be paid for that week's work. The textbox will then allow the user to enter any information they want to send to their boss about that week's work.
7. Once the submit button is clicked then the three values will be sent off to an email (The boss' is the intended target here).