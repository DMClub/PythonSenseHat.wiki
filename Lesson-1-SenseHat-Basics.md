## Learning Objectives

* Display text, single characters and create an image to display on the SenseHat
* Variables, understanding RGB colors
* For a challenge, creation of a matrix representing the SenseHat LEDs

## Coding Concepts

### Variable
A variable is a named location used to store data in the memory. Each variable must have a unique name called identifier. It is helpful to think of variables as container that holds data which can be changed later throughout the program.

### Constant
A type of variable whose value, once set, cannot be changed later on in the program. Constants are written in all capital letters with underscores separating the words.

```python
RED = (255,0,0)
```

### Comments
Comments are very important while writing a program. It describes what's going on inside a program so that a person looking at the source code does not have a hard time figuring it out. You might forget the key details of the program you just wrote in a month's time. So taking time to explain these concepts in form of comments is always helpful.

Comments are not interpreted (run) by Python.

**Single Line Comment**

Use the hash (#) symbol to start writing a comment.

```python
# Colors used for display
RED = (255,0,0)
GREEN = (0,255,0)
BLUE = (0,0,255)
```

**Multiple-line Comment**

Use triple quotes, either ''' or """.

```python
''' Colors used for display
for both background and letters'''
RED = (255,0,0)
GREEN = (0,255,0)
BLUE = (0,0,255)
```

## Good Coding Skills 

### Variable names 

1. Should be descriptive and obvious to what is being stored in them.
1. Should never use special symbols like !, @, #, $, %, etc.
1. Should never start with a digit (aka: number)

**BAD**
```python
grt = "Hello"
greet&show = "Hello"
1greet = "Hello"
```

**GOOD**
```python
greeting = "Hello"
```

Should adhere to the camelCase naming convention - first letter is lower-case, no spaces between words, each subsequent word starts with a capital letter

**GOOD**
```python
defaultBackgroundColor = RED
```

### No 'magic text' or 'magic numbers' in your code

What is 'magic text' or 'magic numbers'? They are a piece of code that is not dynamic, also called 'hard-coded value'. When the requirements change, you will have to come back to your code and find and re-code all your hard coded stuff. Not a good thing to do. 

Any piece of code should be written with the intent that you never have to search through your code when something can be defined with a variable. Then when a specification changes, you just have to update the variable.

**BAD**
```python
sense.show_message("Hello world")
sense.show_message("You're awesome!", text_colour=(255,0,0), back_colour=(0,255,0), scroll_speed=0.05)
```

**GOOD**
```python
''' Colors used for display
for both background and letters'''
RED = (255,0,0)
GREEN = (0,255,0)
BLUE = (0,0,255)

# Read speeds
FAST_READ_SPEED = 0.05
DEFAULT_READ_SPEED = 0.1
SLOW_READ_SPEED = 1.0

# Strings go here
greetingTexasStyle = "Howdy!"
randomSaying = "You're awesome!"

sense.show_message(greetingTexasStyle)
sense.show_message(randomSaying, text_colour=RED, back_colour=BLUE, scroll_speed=FAST_READ_SPEED)
```


### Resources:
* [Raspberry Pi Sense Hat Lesson](https://projects.raspberrypi.org/en/projects/getting-started-with-the-sense-hat)
* [Sense Hat API](https://pythonhosted.org/sense-hat/api/)