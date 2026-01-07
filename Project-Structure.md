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
`event_tile.dart` opens up an `event_info.dart` page. From here users interact with on-screen buttons to book/register interest

## Payment
`payment_manager.dart` deals with calling the Stripe API to get a payment intent.
`checkout.dart` displays the payment confirmation to the user and facilitates purchase.

## Profile
This functions more as a wrapper class. `profile.dart` just returns an instance of the built-in widget `ProfileScreen()`

## Shop
`store_page.dart` displays a series of `item_tile.dart` widgets that can be clicked on to display the item information in `item_info.dart`