# Note:
You can't include an image in this Wiki unless it has a URL so in order to escape that I uploaded my Architecture to a site called PostImage, which allows you to upload images and it displays the image URL in Markdown like so:

[![PostImage.png](https://s11.postimg.org/3m6gcshs3/Post_Image.png)](https://postimg.org/image/xquwy5mv3/)

Handy!

#Front-End:
This is the Front-end (What the user will see):
[![ArchFrontEnd.png](https://s12.postimg.org/xjwmxrtrx/Arch_Front_End.png)](https://postimg.org/image/rvqc6vpfd/)

## Rundown on the Front-End:
Okay, so we have a lot going on in our front end as you can see. We'll begin at the **users** end.
So at the bottom we have **two** users: _User (Has an Account)_ and _User (New to Site)_ who both see the **Index.html** page of the website on first look but these two Users will go on two **different paths** within our 'tree' structure and will only see certain .html pages on authorization.

# _User (New to Site)_:
1. This User hasn't been logged in the database so they will have to enter in their credentials within the provided textboxes to be recognized by the database.
2. As you can see there is a **'signup.html'** image beside the _non-signed-in user_. This is the page that contains the code that generates the **signup** page that the user is now seeing.
3. If the user enters in their credentials then the page should then be submitted and will give the user **access** (see the **key** image, the user is basically 'unlocking' this functionality) to continue on and see the **Internal.html** page and it's functionality.
4. When the user enters in their Username and Password then the database logs this information in a table (qwhich we wil look at below within the Back-end architecture)
5. The **Internal.html** page 'unlocks' the **WorkTracker Website Logged-in site** and all of it's functionality to the user.
6. You can also see an image that shows a code file called **'main.go'**. This file contains all of the functions that we implemented in order to allow the user to choose from dropdown lists, calculate their hourly pay, enter information into a textbox and send it to the boss.

# _User (Has an Account)_:
1. Now let's back-track down our tree-structure and look at the User that already has an account with our WorkTracker website. This user can see the login.html page. Their information has already been logged within the database so they are able to enter in their **Username** and **Password** associated with their account and access the **Internal.html** file right off the bat!
2. The user can use the dropdownlists/textbox on the website now too.

#Back-End
This is the Back-end (What's going on behind the scenes):
[![Arch.png](https://s15.postimg.org/gziqj0otn/Arch.png)](https://postimg.org/image/o2qlymu93/)

#Azure Server:
1. Now, the back-end functionality all goes on behind the scences so the **user** does not have to know about it at all, rather, the **admin** will deal with it. So we'll start at the bottom of the tree.
2. At first we have a cylinder-shaped object that is called a '**data-store**'. This object represents our **Azure Server**. So, basically, we all set up a _database within Azure_ called **godatabase**. (you can see another cylinder-shaped object **within** our **data-store** representing this).
3. To set up the database within Azure you log into the Azure Portal (If you don't have an account you can sign-up for one but it may be a payed service unless you can get an unlock code).
4. Next, go to the plus sign on the sidebar and search for  'mysql database'. Enter in a name for your database, a 'Resource Group' (same name as your database) a pricing tier you want associated with it.
5. Review the legal terms and purchase your database.
6. Now press 'create' and wait for your new database to deploy. You should see a message like this:
[![deployazure.png](https://s13.postimg.org/ysppfh92f/deployazure.png)](https://postimg.org/image/me2xf5hk3/)
7. When the deploying has completed go to your notifications tab and click on 'Deployment succeeded', this should bring you to the properties of your database:
[![deploysucceed.png](https://s15.postimg.org/u92e9443f/deploysucceed.png)](https://postimg.org/image/fd3v1ison/)
8. Now click on your resource link to access the properties you will need to access the server when you want to store information within your main.go file:
[![archmysql.png](https://s14.postimg.org/tezpa5vm9/archmysql.png)](https://postimg.org/image/6qaiale8d/)
9. From here go to properties to see all of the information you will use in MySql Workbench in order to allow a user to be stored.
[![properties.png](https://s16.postimg.org/gji74d251/properties.png)](https://postimg.org/image/ud6jteuq9/)

# MySql WorkBench:
If you want to look at MySql Workbench you can download it from here:

[MySQL Workbench Download](http://www.mysql.com/products/workbench/)

1. Now, as you can see in the architecture diagram of our Back-end, MySql has a 'dependency' arrow (which you'll know about from UML diagrams) and this arrow is pointing at Azure. This is because in order to use workbench you need to enter in the credentials of the server you just set up on azure like so:
[![workbenchsetup.png](https://s16.postimg.org/8w8anebat/workbenchsetup.png)](https://postimg.org/image/t3lqfp8s1/)
2. Enter in a name for your connection (any name). Now as you can see the connection is a standard TCP/IP connection to connect to our RDBMS. We're going to leave it as such.
3. Your HostName will be Localhost (127.0.0.1) automatically but we are going to use the one in the properties of our Azure database we set up which is eu-cdbr-azure-west-a.cloudapp.net.
4. The port name, 3306, will stay the same.
5. The Username is 'root' automatically but we will change this to be the username of our Azure database: b71da173aea4cf.
6. Test your connection and then you will be prompted for a password (Use the one on Azure)
[![azureset.png](https://s15.postimg.org/b00vygxd7/azureset.png)](https://postimg.org/image/ewe7ugicn/)
7. You should now have successfully made a connection!
[![consuc.png](https://s12.postimg.org/yhgr17cul/consuc.png)](https://postimg.org/image/ivzfh90w9/)
8. Now press 'Okay' and click into your new connection:
[![connects.png](https://s16.postimg.org/tqgbokls5/connects.png)](https://postimg.org/image/jgdwpbvwh/)
9. You should now see the database you made on azure within the Database Schema:
[![nav.png](https://s13.postimg.org/xtozptulj/nav.png)](https://postimg.org/image/7y596msrn/)
10. We already have a table called **Users** created. You can query this manually as an admin within MySQL Workbench but we use our code within the Main.go file to access the database and insert users into it when they click 'sign up'.
[![encrypt.png](https://s16.postimg.org/ocz4vtqlx/encrypt.png)](https://postimg.org/image/ic1fyr3zl/)
11. As you can see, the password looks encrypted. Now, it wasn't like this originally. We had to use the plugin: 'golang.org/x/crypto/bcrypt' for golang to encrypt the password that the user enters to increase security on the website and it won't show up to the admin within Workbench either so that makes it doubley secure.