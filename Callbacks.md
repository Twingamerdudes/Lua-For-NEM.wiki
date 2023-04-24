![LuaForNEM](https://user-images.githubusercontent.com/81382687/233855360-e894efbb-b39e-4e24-b7bb-0fcdef48f058.png)
# Callback Functions
## Intro
Callback functions are functions that are called when something happens. To use them, make a function with the name and params of callbacks
listed below.
### Callback
Params: string type, object[] args.

The most generic and basic callback function. Mostly used for gameplay callbacks.
### ButtonCallback_List
Params: int id, string item.

Called whenever a user clicks a button with a list.

### ButtonCallback
Params: int id.

Called when a button with no list is pressed.

## Callback names
Most callbacks are called when the Change Property function is called (more on that later). So the names will be the same as the property. However,
there are unique ones. Like the death and room names. These are called when someone dies or when a room is entered
## Callback args
For the callback function, you may be wondering what args can be. Well, it depends on the callback. The only ones that use args are when a room is entered and on death.

### Death arg
Type: string

The name of the character that died

### Room arg
Type: string

Name of the room that was just entered.