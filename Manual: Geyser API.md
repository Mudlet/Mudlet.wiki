### Geyser.Button:new (cons, container)

Creates a new button and returns it

### Geyser.Button:setState (state)

Sets the state of the button to "up" or "down" and performs all accompanying visual transformations.
 Does not simulate the actual click, see Geyser.Button:press for that

### Geyser.Button:press ()

Handles clicking the button.  If the button is twoState, also handles switching the button's state

### Geyser.Button:setDownCommand (command)

Stores the command to send when clicking the button in its 'down' state

### Geyser.Button:setDownFunction (downFunction)

Stores the function to run when clicking the button in its 'down' state.  Supercedes downCommand

### Geyser.Button:setClickCommand (command)

Sets the command to use when the button is clicked.  If a two state button, will be used for the 'up' state.

### Geyser.Button:setClickFunction (clickFunction)

Sets the function to be run when the button is clicked.  If a two state button, will be used for the 'up' state.

### Geyser.Button:setDownColor (color)

Sets the color to use when the button is in its 'down' state

### Geyser.Button:setColor (color)

Sets the color to use for the button.  If a two state button, will be used for the 'up' state

### Geyser.Button:setDownStyle (style)

Sets the style to use when the button is in its 'down' state

### Geyser.Button:setStyle (style)

Sets the style to use for the button.  If a two state button, will be used for the 'up' state

### Geyser.Button:enableTwoState ()

Enables two state functionality for the button

### Geyser.Button:disableTwoState ()

Disables two state functionality and resets the button state to 'up' if necessary

### Geyser.Button:setMsg (msg)

Set the msg displayed on the button.  If a two state button, will be used for the 'up' state

### Geyser.Button:setDownMsg (msg)

Set the msg displayed on the button when in the 'down' state

### Geyser.Button

A clickable button.
