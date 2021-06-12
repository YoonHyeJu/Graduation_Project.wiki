## Firebase Real-time Database
> Save and synchronize your data to a NoSQL cloud database. Data is synchronized in real time across all clients and data is also available when apps are offline.
The Firebase real-time database is a cloud hosting database. The data is stored in JSON and synchronized in real time to all connected clients. When cross-platform apps are built with iOS, Android, and JavaScript SDK, all clients share a single real-time database instance and receive the latest data with automatic updates.

## Installation and Setup on Android
### Connect apps to Firebase
Adding Firebase to an Android project

### Create Database
1. Navigate to the Real-Time Database section of the Firebase Console. You are prompted to select an existing Firebase project. Follow the Create Database workflow.

2. Select the starting mode for the Firebase security rule.
- Test mode
: This is useful when starting mobile and web client libraries, but allows anyone to read and overwrite data. After completing the test, you must review the Understanding Firebase Real-Time Database Rules section.
Select a test mode to launch the Web, iOS, or Android SDK.
- Lock mode
: Deny all reads and writes from mobile and web clients. An authenticated application server can still access your database.

3. Select the revision of the database. Depending on the selected edition, the database namespace is `<databaseName>.firebaseio.com` or `<databaseName>.<region>.firebasedatabase.app`.

4. Click Finish

### Add real-time database SDKs to apps
Use Firebase Android BoM to declare dependencies of the real-time database Android library in a module (app-level) Gradle file (typically app/build.gradle).

    dependencies { 

        // Import the BoM for the Firebase platform
        implementation platform('com.google.firebase:firebase-bom:28.0.1')

        // Declare the dependency for the Realtime Database library
        // When using the BoM, you don't specify versions in Firebase library dependencies
        implementation 'com.google.firebase:firebase-database'
    }

### 