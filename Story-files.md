The story file is an array of objects. Each object represents one point of the story (story element).


# Overview
- [text](https://github.com/hugo-devs/grumpy-cat/wiki/Story-files#text)
- [fight](https://github.com/hugo-devs/grumpy-cat/wiki/Story-files#fight)
- [pop](https://github.com/hugo-devs/grumpy-cat/wiki/Story-files#pop)
- [advanced_pop](https://github.com/hugo-devs/grumpy-cat/wiki/Story-files#advanced_pop)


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
```enemy``` will set the creature wich to fight against *(note that the name is case-sensitive)*  
```lvl```will set the level of that creature *(note that there are no quotes around the number)*  

## pop
This will create a pop-up with the text and (optional) title provided.

````JSON
{
	"type": "pop",
	"value": "Hey"
}
````
the ```value``` key will set the text to display.

````JSON
{
	"type": "pop",
	"value": "Lorem ipsum dolor sit amit.",
	"title": "I am a header"
}
````
If a ```title``` key is provided it will be displayed bigger and bold over the ```value```.


## advanced_pop
This will give you more options to control your pop-up.
````JSON
{
	"type": "advanced_pop",
	"title": "Hello",
	"text": "from Australia",
	"timer": 2000
}
````
This will produce a pop-up that will close after 2000ms. Note that ```value``` is replaced by the ```text```-key.
For all options see <http://tristanedwards.me/sweetalert> (there are a lot).

## sound (WIP)
You can play a sound like so:
````JSON
{
	"type": "sound",
	"sound_id": "/tracks/293"
}
````
Note that all sounds must be from [soundcloud](https://soundcloud.com).  
The ```sound_id``` is what comes after ```https://soundcloud.com``` in the URL of a sound.  

So if the URL is ```https://soundcloud.com/name/sound``` the ```sound_id``` would be ```/name/sound```.  