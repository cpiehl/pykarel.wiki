* [World](https://github.com/cpiehl/pykarel/wiki/API-Reference#world)
    * [Debug Tools](https://github.com/cpiehl/pykarel/wiki/API-Reference#debug-tools)
* [Karel](https://github.com/cpiehl/pykarel/wiki/API-Reference#karel)
    * [Actions](https://github.com/cpiehl/pykarel/wiki/API-Reference#actions)
    * [Observations](https://github.com/cpiehl/pykarel/wiki/API-Reference#observations)
    * [Exceptions](https://github.com/cpiehl/pykarel/wiki/API-Reference#exceptions)
* [Constants](https://github.com/cpiehl/pykarel/wiki/API-Reference#constants)

## World

#### _class_ `Karel`.**World**(_filename_[, _robots_])

> The constructor takes one argument which is a string containing the filename of the world file to be loaded.  _robots_ is a list-like object containing _Robot_ objects, if present will automatically add the robots to the new world.

#### `World`.**add_robot**(_robot_)

> Adds the _Robot_ object to the world.

#### `World`.**set_speed**(_speed_)

> Takes one integer argument _speed_ between 1 and 4 and sets the world simulation speed.  1 is slowest, 4 is fastest.

### Debug Tools

#### `World`.**add_breakpoint**()

> Adds a single breakpoint at this location, pausing until user presses ENTER to continue.

#### `World`.**begin_step**()

> Adds breakpoints between all Robot commands between **begin_step** and **end_step**.

#### `World`.**end_step**()

> Resume running commands normally.

## Karel

#### _class_ `Karel.**Robot**(_xcoord_, _ycoord_, _direction_[, _beepers_])

> The constructor takes three integer arguments and creates a new robot at the given x- and y-coordinates, facing the given _direction_.  If present, the integer _beepers_ sets the inital number of beepers in the robot's beeper storage.
>
> See also: [Directions](https://github.com/cpiehl/pykarel/wiki/API-Reference/_edit#karelnorth-karelwest-karelsouth-kareleast)

### Actions

#### `Robot`.**move**()

> Moves the robot forward one step.  Raises _Robot.MovementError_ if there is no room to move.
>
> See also: [Exceptions](https://github.com/cpiehl/pykarel/wiki/API-Reference#exceptions)

#### `Robot`.**turnleft**()

> Changes the robot's direction 90 degrees counterclockwise.

#### `Robot`.**pick_beeper**()

> If there is a beeper in front of the robot, pick it up and place in beeper storage.  Otherwise, raises _Robot.PickBeeperError_.
>
> See also: [Exceptions](https://github.com/cpiehl/pykarel/wiki/API-Reference#exceptions)

#### `Robot`.**put_beeper**()

> Places a beeper from the robot's beeper storage in front of the robot.  If there is no room to place a beeper or a beeper already exists in that location, raises _Robot.PutBeeperError_.  If robot's beeper storage contains no beepers, raises _Robot.OutOfBeepersError_
>
> See also: [Exceptions](https://github.com/cpiehl/pykarel/wiki/API-Reference#exceptions)

### Observations

#### `Robot`.**front_is_clear**()

> Returns True if robot can safely move forward, otherwise False.

#### `Robot`.**check_beeper**()

> Returns True if space in front of robot contains a beeper, otherwise False.

#### `Robot`.**beeper_count**()

> Returns number of beepers currently in robot's beeper storage.

### Exceptions

#### _exception_ `Robot`.**PutBeeperError**

> Raised when robot attempts to put a beeper in an invalid location.

#### _exception_ `Robot`.**PickBeeperError**

> Raised when robot tries to pick up a nonexistant beeper.

#### _exception_ `Robot`.**OutOfBeepersError**

> Raised when robot attempts to put a beeper while beeper storage is empty.

#### _exception_ `Robot`.**MovementError**

> Raised when robot attempts to move to an invalid location.

## Constants

#### Karel.**NORTH**, Karel.**WEST**, Karel.**SOUTH**, Karel.**EAST**

> Always point in their indicated direction.