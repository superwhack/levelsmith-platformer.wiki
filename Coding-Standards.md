# Coding Standards

***

## **Naming Conventions**
_No numbers in names except for files!!!_

**Variables:** 
* Name: camelCase
```python
var exampleVariable
```

**Constants:** 
* Name: ALL_CAPS
```python
const EXAMPLE_CONSTANT
```

**Enums:** 
* Name: PascalCase
* Members: ALL_CAPS
```python
enum ExampleEnum {
WALKING,
IDLE,
JUMPING
}
```

**Functions:** 
* Name: snake_case
* Parameters: camelCase
```python
func example_function_name():
```

**Classes:** 
* Name: PascalCase
```python
class BaseEnemyClass
```

**Files/Scenes/Scripts:** 
* Name: PascalCase
```
res://LevelFolder
TutorialLevel.tscn
PlayerScript.gd
```

***

## **Commenting**

_Always include a single space between the start of a comment and the first word, additionally always capitalise the first letter._

**Functions:**
* 2 Hashtags
* Summary of the functions
* Descriptions of the fields
* Return value
* Comments in code blocks where necessary describing complex sections
* Include any references/resources used

```python
## Adds two numbers together
## x: First number 
## y: Second number 
## Returns the sum of both numbers
## https://stackoverflow.com/questions
func add_nums(x: int, y: int) -> int:
	# Adds both numbers together
	return x + y
```