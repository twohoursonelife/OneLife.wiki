# File Formats

## Transition files
The file name is the obj id + obj id and the first two numbers in the file are the resulting obj ids from those two items.
From twotech processing, its found that each value from left to right corrosponds to:
- New Actor ID
- New Target ID
- Auto Decay Seconds
- Actor Min Use Fraction
- Target Min Use Fraction
- Reverse Use Actor
- Reverse Use Target
- Move (Move number, for moving transitions like animals? Need more info)
- Desired Move Distance
- No Use Actor
- No Use Target

For example, as seen [here](https://twotech.twohoursonelife.com/8866-Ostrich-head)
'Ostrich - head' turns into 'Ostrich' after 10 seconds. (Ostrich with head in the ground, takes head out of the ground)

The transition file for that transition is named `-1_8866.txt` and contains:
`0 8863 10 0.000000 0.000000 0 0 0 1 0 1`