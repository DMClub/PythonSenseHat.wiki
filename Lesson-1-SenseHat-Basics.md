## Learning Objectives

* Display text, single characters and create an image to display on the SenseHat
* Variables, understanding RGB colors
* For a challenge, creation of a matrix representing the SenseHat LEDs

## Coding Concepts

### Variable
A variable is a named location used to store data in the memory. Each variable must have a unique name called identifier. It is helpful to think of variables as container that holds data which can be changed later throughout the program.

### Constant
A type of variable whose value, once set, cannot be changed later on in the program. Constants are written in all capital letters with underscores separating the words.

> `RED = (255,0,0)`

## Good Coding Skills 

### Variable names 

Should be descriptive and obvious to what is being stored in them

**BAD**
> `ms = "Hello"`

**GOOD**
> `greeting = "Hello"`

Should adhere to the camelCase naming convention - first letter is lower-case, no spaces between words, each subsequent word starts with a capital letter

**GOOD**
> `defaultBackgroundColor = RED`

* No 'magic text' or 'magic numbers' in your code

> `sense.show_message("Hello world")`
> `sense.show_message("Astro Pi is awesome!", text_colour=(255,0,0), back_colour=(0,255,0), scroll_speed=0.05)`

### Resources:
* [Raspberry Pi Sense Hat Lesson](https://projects.raspberrypi.org/en/projects/getting-started-with-the-sense-hat)