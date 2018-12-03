##### Database
Never, ever access the database without using the classes and functions provided in ch.epfl.sweng.favor.database !
###### Users
The User class is the internal representation of the user in our app. 
Users can be queried from the database in multiple ways:

```java
new User(String id)
new User()
```

Creating a user with `new User(String id)` allows you to create an instance of an existing User. If you need the information from this user on the phone please call `Database.getInstance().updateFromDb(myNewUser)` passing in as a parameter the new User that you created.

Using the default constructor will create a new user that was a new user ID

The user gender is `M` or `F`. The internal representation is a String but except if you are using the gender inside the database package this should not be of any interest to you.


###### Favors
The Favor object is the internal representation of a favor that is on offer in our app.

Favor can be queried from the database in multiple ways:

```java
new Favor(String id)
new Favor()
```

Similar to user the `new Favor(String id)` allows you to create a new Favor. If the favor id is one of a preexisting one a call to  `Database.getInstance().updateFromDb(myNewFavor)` will get all the information stored in the database on this favor. This is how you query the database for favors.

Crating a `new Favor()` will yield a new favor with a brand new id that uniquely identifies it. This is how you add new favors to the db


###### Email Notification

This feature enables emails to be send to a specified source from anywhere in the app.

```java
import ch.epfl.sweng.favors.utils.email.EmailUtils;

 /**
     * Sends an email to `to` originating from `from`.
     *
     * @param from - the originating source of the email
     * @param to - whom the email will be send
     * @param subject - subject/header of the email
     * @param message - the main body of the email
     * @param context - the current context that is using this method
     * @param successMsg - text that will be displayed as a toast if the email is successfully send
     * @param failureMsg - text that will be displayed as a toast if the email fails to be send
     */
EmailUtils.sendEmail("SOURCE_EMAIL", "DESTINATION_EMAIL,
                    "AN AMAZING SUBJECT",
                    "MAIN BODY OF THE MESSAGE",
                    getActivity(),
                    "TEXT DISPLAYED ON SUCCESS",
                    "TEXT DISPLAYED ON FAILURE");
```

The app is using MailGun for sending the emails. Detailed logs can be seen at the following webpage: https://app.mailgun.com/
Please file a request with Jmion to be able to consult the logs in case of issues sending emails.

*source of inspiration : https://www.simplifiedcoding.net/mailgun-android-example/*


