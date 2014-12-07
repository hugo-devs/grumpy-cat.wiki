The story file is an array of objects. Each object represents one point of the story (story element).

# Element types
There are 4 types of story elements: ```text```, ```fight```, ```pop``` and ```advanced_pop```  
Every element has a ```type``` key that tells the game what type that element is.
````JSON
"type": "text"
````

## text
This type outputs a message to the timeline on the left of the screen. If playing on a cellphone the timeline will be pulled out.

````JSON
{
	"type": "text",
	"value": "Wow, you beat the Dymynator!"
}
````
The ```value``` key sets the text to display.  
The ```type``` key will tell the game that this is a ```text```element

## fight
This type will start a fight with a creature of the lvl set.

````JSON
{
	"type": "fight",
	"enemy": "Avus-Avis",
	"lvl": "1"
}
````
