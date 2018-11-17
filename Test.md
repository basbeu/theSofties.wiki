
Can be run with the following command:

``` bash
./gradlew build connectedCheck jacocoTestReport
```

## API Reference

##### Database

###### Users

[Please insert the most important API functionality with description and example here for database]

```java
code example goes here
```

###### Favors

[Please insert the most important API functionality with description and example here for database]

```
code example goes here
```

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


## Installation

For installing this project in the development environment you will need:

- Gradle
- Java v.1.8
- Android SDK (target: v.28, minimum: v.15)

###### Libraries

- Jacoco (testing & code coverage)

- Espresso (UI testing)

- Firebase (core, auth)

- Retrofit (email)

## Credits

This work is a project of the incredible Softies

- Alexander
- Andrea
- Bastien
- Charline
- Jeniffer
- Jeremy
- Nicolas
