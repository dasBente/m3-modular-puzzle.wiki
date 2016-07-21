# Controller-Module Communication Protocol

The controller communicates with the puzzle modules using I2C/TWI. The controller assumes the role of the master (joining the I2C bus without a address) and the modules take the roles of slaves with some static address between 8 and 127. Each module that joins the bus must have it's own unique address.

## General Procedure

On game-start, the controller needs to retrieve the participating modules addresses. For this, the controller can simply try to achieve a connection with every possible address (in the address space of 8 through 127) and stop once all addresses have been tried out or once the maximal number of allowed modules have been found.

Once the game has started, the controller has to continuously communicate with the modules to check their current state. For this purpose, a protocol will be employed to ensure a formal communication between modules and controller. 

## Protocol elements

The protocol consists of control-bytes, the master can send to request certain information or actions from the modules and their expected response to these. Here, a response value of **0xff** signals that a module is currently busy and can not yet respond to the controllers query.

### 0 - reserved
This controll-byte is not yet in use.

### 1 - game start / reset
This controll-byte signals the module to prepare for a new game round. The controller can (and should) also send one additional byte containing a seed for the module randomization. Expected responses are:
* 0: module failed to start a new game
* 1: module succesfully started a new game

Using the not yet tested [needy-modules](https://github.com/dasBente/m3-modular-puzzle/tree/needy-modules) branch, a module can also declare itself as needy by sending a 2. This means, rather than beeing a solvable module, it will need the player to occasionally solve some task so that it won't trigger a failure and reduce the players lifes. Needy modules don't count towards puzzle completion, thus a puzzle is solved once all non-needy modules are solved. The implementation of normal modules is not impacted by this protocol change.

### 2 - request state
With this, the controller signals for the module to send information concerning it's current state. Expected responses for possible states of a module are:
* 0: nothing happened (module is still active)
* 1: the user triggered a fail condition (the controller will reduce the players tries and check for game over)
* 2: the module was solved
* 3: internal module error (should not happen)

### 3 - game ended
This is the signal for a module that the game has ended (or that the module is to be shut down). Expected responses are:
* 0: shut down failed
* 1: acknowledgement