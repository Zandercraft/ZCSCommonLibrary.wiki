## How to Import
```python
from zcscommonlib import functions
```


### Month - functions.month()

---
#### Purpose 
Takes an input of an integer and returns a string of the month of that number.

#### Args
**num (int)**: The number of the month.

#### Returns
The month's name in string format.

#### Example
```python
# Imports
from zcscommonlib import functions

# Main program logic
month = functions.month(5)

print(month)

# Output: May
```

### Typed Input - functions.typed_input()

---
#### Purpose 
Gets the input from a user, persisting until the input of the right type is received with an optional input
message and error message.

#### Args
**type_in (str)**: The type of input to require of the user (int, float, str, bool).<br />
**input_msg (str)**: The message to display to the user when getting input.<br />
**error_msg (str)**: The error to log to console when an input of the wrong type is given.<br />

#### Returns
The input provided from the user in the desired format.

#### Example
```python
# Imports
from zcscommonlib import functions

# Main program logic
userInput = functions.typed_input("int", "Please input an integer to multiply by 11: ", "This is not a valid integer.")
# User input: "Please input an integer to multiply by 11: 5"
print(str(userInput * 11))

# Output: 55
```

### Random Value - functions.random_value()

---
#### Purpose 
Takes an array and returns a random value from it.

#### Args
**array (list)**: An array to retrieve the value from.<br />

#### Returns
A random value from the array

#### Example
```python
# Imports
from zcscommonlib import functions

# Main program logic
myArray = ['value1', 'value2', 'value3']
randomArrayValue = functions.random_value(myArray)

print(randomArrayValue)

# Output: value2
```