![LuaForNEM](https://user-images.githubusercontent.com/81382687/233855360-e894efbb-b39e-4e24-b7bb-0fcdef48f058.png)
# Callback Functions
## Intro
Callback functions are functions that are called when something happens. To use them, make a function with the name and parameters of callbacks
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

### Property names
Most callbacks involving the ChangeProperty function have the name of the changed property.

**Important!!! Some property changes do not output a callback like corpushp**
## Callback args
For the callback function, you may be wondering what args can be. Well, it depends on the callback. The only ones that use args are when a room is entered, on death, and some change property calls.

### Death args
#### Name
Type: string

The name of the character that died
#### Killer Name
Type: string

The name of who killed the character
#### Source name
Type: string

What was used to kill the character

### Room args
#### Name
Type: string

Name of the room that was just entered.

## Examples
Check if the Player is dead
```lua
function Callback(ctype, args)
    if ctype == "death" then
        if args[1] == Player then
            Notice("Player has died")
        end
    end
end
```
Check if someone's ragdoll state is changed (using ChangeProperty)
```lua
function Callback(ctype, args)
    if ctype == "ragdoll" then
        Notice("Ragdoll state has been changed")
    end
end
```

### Custom Menu arg
This is called when a button is clicked from a custom menu. The name of the callback is the name of the button that was clicked.

```lua
function Start()
    AddMenu("My Menu")
    AddElement("My Menu", "My Button", "button")
end
function Callback(ctype, args)
    if ctype == "My Button" then
        Notice("Button has been clicked")
    end
end
```