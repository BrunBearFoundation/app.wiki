### The goal of the app is to provide the following key functions:
- Signing up to volunteer/get involved
- Applying to grants and awards
- Profile customisation
- Booking onto events*
- Buying books*

*requires [payment](url)

# The Database
The app uses a non-relational databse (Firestore Database) hosted on Firebase.

**applications**
- Stores user responses for each application

chat_rooms
- Stores all messages sent by users

events
- Stores events information and details

mail
- This is used by a plugin to automatically send out emails

store
- Prices and product information for the in-app store

users
- Display names and permissions for users
