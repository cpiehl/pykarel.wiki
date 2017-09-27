* [Maze Solver](https://github.com/cpiehl/pykarel/wiki/Examples#maze-solver)
* [Multiple Robots](https://github.com/cpiehl/pykarel/wiki/Examples#multiple-robots)
* [Roomba Beeper Vacuum](https://github.com/cpiehl/pykarel/wiki/Examples#roomba-beeper-vacuum)
* [Snake](https://github.com/cpiehl/pykarel/wiki/Examples#snake)

## Maze Solver
Solves a maze using the left-turn-only method.  Expects maze to have a single entrance at the top and a single exit at the bottom.
```
######### #
#     #   #
# ### # ###
# #       #
# ####### #
#   #     #
### # #####
#   # #   #
### # ### #
#   #     #
######### #
```
```python
import Karel

def turnright():
	karel.turnleft()
	karel.turnleft()
	karel.turnleft()

world = Karel.World("worlds/11x11-maze.txt")
#~ world = Karel.World("worlds/39x39-maze.txt")
mazestart = {'x':world.grid[0].index(' '), 'y':0}
mazeend = {'x':world.grid[-1].index(' '), 'y':len(world.grid)-1}
karel = Karel.Robot(mazestart['x'], mazestart['y'], Karel.SOUTH, beepers=100)
world.add_robot(karel)
world.set_speed(2)

while karel.y != mazeend['y'] or karel.x != mazeend['x']:
	# check free space right, straight, left, or turn around
	turnright()
	while True:
		if karel.front_is_clear():
			break
		karel.turnleft()
	karel.move()
```

## Multiple Robots
Demonstrates adding multiple robots to the same world and moving them independently.
```python
import Karel

outer_corners = [
	(4, 2),
	(16, 2),
	(16, 8),
	(4, 8)
]
inner_corners = [
	(7, 3),
	(13, 3),
	(13, 7),
	(7, 7)
]
outer_karels = [
	Karel.Robot(outer_corners[0][0], outer_corners[0][1], Karel.EAST),  # 3>1
	Karel.Robot(outer_corners[1][0], outer_corners[1][1], Karel.SOUTH), # 2>2
	Karel.Robot(outer_corners[2][0], outer_corners[2][1], Karel.WEST),  # 1>3
	Karel.Robot(outer_corners[3][0], outer_corners[3][1], Karel.NORTH), # 0>0
]
inner_karels = [
	Karel.Robot(inner_corners[0][0], inner_corners[0][1], Karel.SOUTH), # 2>3
	Karel.Robot(inner_corners[1][0], inner_corners[1][1], Karel.WEST),  # 1>0
	Karel.Robot(inner_corners[2][0], inner_corners[2][1], Karel.NORTH), # 0>1
	Karel.Robot(inner_corners[3][0], inner_corners[3][1], Karel.EAST),  # 3>2
]
center_karel = Karel.Robot(10, 5, Karel.NORTH)

world = Karel.World("worlds/10x20-room-closed.txt",
	outer_karels + inner_karels + [center_karel]
);

while True:
	world.step_delay = 0
	for karel in outer_karels:
		karel.move()
		if (karel.x, karel.y) == outer_corners[-karel.dir]:
			karel.turnleft()
			karel.turnleft()
			karel.turnleft()
	for karel in inner_karels:
		karel.move()
		if (karel.x, karel.y) == inner_corners[-(karel.dir - 1) % 4]:
			karel.turnleft()
	world.set_speed(1)
	center_karel.turnleft()
```

## Roomba Beeper Vacuum
Fully cleans a room of all beepers, then returns to its starting position.  Expects to start anywhere along the North wall.
```
#▼####################
#   o           o    #
#   oo   o           #
#          o        o#
#    o               #
#    o               #
#                    #
#     o       o      #
#         o         o#
#         o          #
# ooooo              #
#o             o     #
######################
```
```python
import Karel

def turnright():
	karel.turnleft()
	karel.turnleft()
	karel.turnleft()

def scoop():
	if karel.check_beeper():
		karel.pick_beeper()
	karel.move()

karel = Karel.Robot(1, 0, Karel.SOUTH)
world = Karel.World("worlds/11x20-roomba.txt")
#~ karel = Karel.Robot(8, 0, Karel.SOUTH)
#~ world = Karel.World("worlds/11x20-roomba-hard.txt")
world.add_robot(karel)
world.set_speed(3)

x_dist = 0
# clean room
while karel.front_is_clear():
	scoop()
	karel.turnleft()
	# move across
	while karel.front_is_clear():
		scoop()
		x_dist += 1
	# go down one row
	turnright()
	if karel.front_is_clear():
		scoop()
	turnright()
	# move back
	while karel.front_is_clear():
		scoop()
		x_dist -= 1
	karel.turnleft()

# go home, for funsies
while karel.dir != Karel.WEST:
	karel.turnleft()
while karel.front_is_clear():
	karel.move()
	x_dist -= 1
while karel.dir != Karel.NORTH:
	karel.turnleft()
while karel.front_is_clear():
	karel.move()
if x_dist != 0:
	turnright()
	while karel.front_is_clear() and x_dist != 0:
		scoop()
		x_dist += 1
	karel.turnleft()
	karel.move()
karel.turnleft()
karel.turnleft()
```

## Snake
Hacked together emulation of the game Snake using Karels as the tail.
```python
import Karel
import random

def move_snake(dir):
	x = world.robots[0].x + Karel.Robot.moves[dir]['x']
	y = world.robots[0].y + Karel.Robot.moves[dir]['y']

	world.robots[-1].x = x
	world.robots[-1].y = y
	world.robots[-1].dir = dir
	world.robots = world.robots[-1:] + world.robots[:-1]

def eat(x, y, dir):
	karel.pick_beeper()
	world.add_robot(Karel.Robot(x, y, dir))
	world.robots = world.robots[-1:] + world.robots[:-1]
	if len(world.robots) >= (world.height - 2) * (world.width - 2):
		return -1, -1
	return new_beeper()

def new_beeper():
	(x, y) = (world.robots[0].x, world.robots[0].y)
	while (x, y) in [(r.x, r.y) for r in world.robots]:
		x = random.randint(1, world.width - 2)
		y = random.randint(1, world.height - 2)
	world.grid[y][x] = 'o'
	return x, y

world = Karel.World("worlds/10x20-room-closed.txt")
world.add_robot(Karel.Robot(1, 1, Karel.EAST))
world.set_speed(3)

(x, y) = new_beeper()

while True:
	karel = world.robots[0]

	# Boring non-AI pathing algorithm
	if karel.y == 1:
		if karel.x == 20:
			karel.dir = Karel.SOUTH
		else:
			karel.dir = Karel.EAST
	elif karel.y == 10:
		if karel.x % 2 == 0:
			karel.dir = Karel.WEST
		else:
			karel.dir = Karel.NORTH
	elif karel.y == 2 and karel.x != 1:
		if karel.dir == Karel.NORTH:
			karel.dir = Karel.WEST
		elif karel.dir == Karel.WEST:
			karel.dir = Karel.SOUTH

	if karel.front_is_clear():
		if karel.check_beeper():
			(x, y) = eat(x, y, karel.dir)
		else:
			move_snake(karel.dir)

		world.print_world()
	else:
		break
```