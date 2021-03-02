## How to Import
```python
from zcscommonlib import zcsmath
```


### Haversine (Great Circle Distance) - functions.great_circle()

---
#### Purpose 
Calculates the great circle distance between two points on the
earth (specified in decimal degrees), returns the distance in
meters.

#### Args (In order)
**lon1 (float)**: The longitude of the first point.<br />
**lat1: (float)**: The latitude of the first point.<br />
**lon2: (float)**: The longitude of the second point.<br />
**lat2: (float)**: The latitude of the second point.<br />

#### Returns
The distance in meters between the two sets of coordinates.

#### Example
```python
# Imports
from zcscommonlib import functions

# Main program logic
distance = functions.great_circle(52.370216, 4.895168, 52.520008, 13.404954)

print(distance)

# Output: 947546.2822650459
```