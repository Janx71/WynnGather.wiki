# Customising info line panels
 
## How do I change the contents of my info lines?
* Open the info menu with the command /gather menu.
* You will see a total of 11 text boxes. This is where you can edit the lines.
* It is advised, that you always start at the top. Empty lines represent an empty line in the info panel.
* Get access to variables and formatting codes by putting them into curly brackets. List of all var and codes below.
* Text outside of curly brackets will just be displayed as text

## Order of formatting codes
* It is best practice to put formatting codes like {OBFUSCATED} after colour codes like {RED}.
* Formatting codes will not work an variables with a set colour like {progress}.
* Formatting is reset at the end of every line. No need to do that yourself.

## List of all colour codes
* AQUA
* BLACK
* BLUE
* DARK_AQUA
* DARK_BLUE
* DARK_GRAY
* DARK_GREEN
* DARK_PURPLE
* DARK_RED
* GOLD
* GRAY
* GREEN
* LIGHT_PURPLE
* RED
* WHITE
* YELLOW

## List of all formatting codes
* BOLD
* ITALIC
* OBFUSCATED
* RESET
* STRIKETHROUGH
* UNDERLINE

## List of all gathering variables
* **nodesMined**:        Number of nodes mined since start.
* **nodesPerMinute**:    Number of nodes per minute rounded to a full number.
* **xpPerHour**:         Xp per hour formatted to use k, m, b for thousand, million, billion.
* **nextLevel**:         Percentage to next level without "%" at the end.
* **type**:              Type of resource you are mining (like "Dernic").
* **time**:              time since start formatted as "hh:mm:ss".
* **progress**:          progress of gathering current node. Only displayed while gathering node.
* **durability**         Shows how much durability the tool that you are holding has left. For example 27/160

## Examples of customised lines
![image](https://user-images.githubusercontent.com/85350903/225029186-8e9bd45e-3aec-4da5-ae3a-ee086d63da8c.png)\
`{RED}Resource type: {AQUA}{BOLD}{type}`\
`{RED}Time spent: {AQUA}{BOLD}{time}`\
`{RED}Nodes mined: {AQUA}{BOLD}{nodesMined}`\
`{RED}Nodes per minute: {AQUA}{BOLD}{nodesPerMinute}`\
`{RED}Percentage to next Level: {AQUA}{BOLD}{nextLevel}%`\
`{RED}XP per hour: {AQUA}{BOLD}{xpPerHour}`\
`{progress}`\
\
\
![image](https://user-images.githubusercontent.com/85350903/225031407-7e71b045-fdae-4dba-80d2-c2b44d031261.png)\
`{RED}{BOLD}{OBFUSCATED}huiudwhiduhvideuhviuerhver`\
`{GREEN}Resource type: {AQUA}{BOLD}{type}`\
`{GREEN}Time spent: {AQUA}{BOLD}{time}`\
`{GREEN}Nodes mined: {AQUA}{BOLD}{nodesMined}`\
`{GREEN}Nodes per minute: {AQUA}{BOLD}{nodesPerMinute}`\
`{GREEN}Percentage to next Level: {AQUA}{BOLD}{nextLevel}%`\
`{GREEN}XP per hour: {AQUA}{BOLD}{xpPerHour}`\
`{RED}{BOLD}{OBFUSCATED}huiudwhiduhvideuhviuerhver`\
\
\
![image](https://user-images.githubusercontent.com/85350903/225033050-f09ee5bb-c0fe-4de9-999f-f9362f5d21ee.png)\
`{BLUE}{ITALIC}Resource type: {GOLD}{UNDERLINE}{type}`\
`{BLUE}{ITALIC}Time spent: {GOLD}{UNDERLINE}{time}`\
`{BLUE}{ITALIC}Nodes mined: {GOLD}{UNDERLINE}{nodesMined}`\
`{BLUE}{ITALIC}Nodes per minute: {GOLD}{UNDERLINE}{nodesPerMinute}`\
`{BLUE}{ITALIC}Percentage to next Level: {GOLD}{UNDERLINE}{nextLevel}%`\
`{BLUE}{ITALIC}XP per hour: {GOLD}{UNDERLINE}{xpPerHour}`
