# skill_descriptions.json

This file can be either really simple or really complicated, depending on how much information you want to put in and how nice you want it to look. empty, this file looks like this:
```json
{
  "descriptions": {
    
  }
}
```

## Simple Descriptions

"Simple descriptions," as used here, refers to descriptions only have a single line of text. If you were to make a Research with the name "Backpacks", then your simple research description might look something like this.
```json
"Backpacks": {
  "text": "Unlocks the Backpacks mod."
}
```
## Complex Descriptions

Complex descriptions are a bit more...complex. These descriptions can have colored text, italics, bolded text, and just generally have the potential to look a _lot_ nicer than simple descriptions. But they are undoubtedly more work. Let's say, for this example, that you have a research named "Automation and Attacks". This research is a custom research that locks the autocrafters from various mods, as well as minecraft's diamond sword. One way you could format this description is as follows:
```json
"Automation and Attacks": [
  {
    "text": "Unlocks various "
  },
  {
    "text": "autocrafters",
    "color": "blue",
    "italic": true
  },
  {
    "text": " from different mods.\n\nAlso unlocks the "
  },
  {
    "text": "diamond sword",
    "bold": true
  }
]
```
The way this description would end up reading is (without formatting)
```
Unlocks various autocrafters from different mods.

Also unlocks the diamond sword
```
The word "autocrafters" would be blue and italicized, and "diamond sword" would be in bold, but it would all show up as one full block of text. Note that, rather than using {} like the Backpacks example above, this uses [], with {} entries inside of them.