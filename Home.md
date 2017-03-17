# Firebase: authentication, real time database and storage
This project shows how to do an authentication using **Firebase Auth**, save an image with **Firebase Storage** and retrieve user's data through **Firebase Real Time Database**.

# Application flow
An user can create an account giving some information such as name, last name, emal and password. Then, can choose an image profile. Here, there is a consideration:

* application running in **API >= 23**, user must to decide if give permission to read storage. This is because application needs to give the posibility of search an image in the device. If user deny, then can't choose an profile image and application will use a default image.
* application running in **API < 23**, user can choose an image profile whitout give any permission.

After that, if all information gave is correct, a new user is registered in **Firebase**.

On the other hand, an user that already has an account can log in and see his profile image with some data.

# How to integrate Firebase?

You'll need to create an application in **[Firebase console](https://firebase.google.com/?hl=en-419)**. After that, create a project in Android Studio and then add Firebase into the project. See this [documentation](https://firebase.google.com/docs/android/setup) to understand how to do it.

# Project structure
Let's go structure the project using **MVC pattern** ( Models-Views-Controllers ):

* com.yourpackagename.views
* com.yourpackagename.controllers
* com.yourpackagename.models

Inside the **views** package, you'll find the following activities,
* LauncherActivity
* LoginActivity
* MainActivity
* SignInActivity
* SignInPictureActivity

Inside the **models** package, you'll find the class UsserLogged.

Finally, inside the **controllers** package, you'll find,
* LoginController
* SignInController
* SignInPictureController
* MainController

To work with **Firebase**, I created three singletons. One for each feature I use,
* FirebaseAuthManager: to permit the user's sign in and/or authentication
* FirebaseStorageManager: to save and retrieve an image
* FirebaseRealTimeManager: to save a user model in database.

You can see these in the **firebasemanager** package. This package works as a **DAO**.

There is a last package (**utils**) that contains a class (Utils) which I use to define common functionalities.

