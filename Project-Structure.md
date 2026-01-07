# Pages
Each folder contains a main file, that is loaded by navigation state handling with the format `<name>_page.dart`
## Apply
`question.dart` stores and formats the data for the question.
`apply_page.dart` contains a series of apply tiles, which when clicked on, open up `application.dart` which contains a series of `field/application_field.dart` subclasses.

The rest of the files are Containers with sub-elements to help with the design and layout of the page

## Chat
Every `room_tile.dart` opens up a `chat_room.dart`.
Messages are loaded from the [database]() then formatted and stored in `message.dart` and displayed in the chat rooms.

## Events

