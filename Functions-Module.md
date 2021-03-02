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

### Input Verify - functions.inputverify()

---
#### Purpose 
Gets the input from a user, persisting until the input of the right type is received with an optional input
message and error message.

#### Args
**typein (str)**: The type of input to require of the user (int, float, str, bool).<br />
**inputmsg (str)**: The message to display to the user when getting input.<br />
**errormsg (str)**: The error to log to console when an input of the wrong type is given.<br />

#### Returns
The input provided from the user in the desired format.