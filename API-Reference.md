* [World](https://github.com/cpiehl/pykarel/wiki/API-Reference#world)
* [Karel](https://github.com/cpiehl/pykarel/wiki/API-Reference#karel)
    * [Karel Actions]()

## World

_class_ `Karel`.**World**(_filename_[, _robots_])

The constructor takes one argument which is a string containing the filename of the world file to be loaded.  _robots_ is a list-like object containing _Robot_ objects, if present will automatically add the robots to the new world.

`World`.**add_robot**(_robot_)

Adds the _Robot_ object to the world.

`World`.**set_speed**(_speed_)

Takes one integer argument _speed_ between 1 and 4 and sets the world simulation speed.  1 is slowest, 4 is fastest.

## Karel

_class_ `Karel.**Robot**(_xcoord_, _ycoord_, _direction_[, _beepers_)

The constructor takes three integer arguments and creates a new robot at the given x- and y-coordinates, facing the given _direction_.  If present, the integer _beepers_ sets the inital number of beepers in the robot's beeper storage.

### Actions

`Robot`.**move**()

Moves the robot forward one step.  Raises _Robot.MovementError_ if there is no room to move.

`Robot`.**turnleft**()

Changes the robot's direction 90 degrees counterclockwise.

`Robot`.**pick_beeper**()

If there is a beeper in front of the robot, pick it up and place in beeper storage.  Otherwise, raises _Robot.PickBeeperError_.

`Robot`.**put_beeper**()

Places a beeper from the robot's beeper storage in front of the robot.  If there is no room to place a beeper or a beeper already exists in that location, raises _Robot.PutBeeperError_.  If robot's beeper storage contains no beepers, raises _Robot.OutOfBeepersError_

## Observations

`Robot`.**front_is_clear**()

Returns True if robot can safely move forward, otherwise False.

`Robot`.**check_beeper**()

Returns True if space in front of robot contains a beeper, otherwise False.

`Robot`.**beeper_count**()

Returns number of beepers currently in robot's beeper storage.