# Variable
* id: ***str***
* _husband: ***Individual***
* _wife: ***Individual***
* _marriedDate: ***tuple***
* _divorced: ***tuple***
* _children: ***list<Individual>***

# Function
## __init__(self, id: str, name: str = None, gender: str = None, birth_date: str = None, death_date: str = None, family = [], parent_family = None):

This is the class for individual. <br>
id is the only variable that is required. If other variable does not exist, it would return None<br>
***every element of family is a Family variable***<br>
***parent_family is a Family variable***<br>
if family does not exist, it would return a empty list
    
***all date value are passed in as str, and saved as tuple with formate (year, month, day)***<br>

all get and set would not display here.<br>

## change_date_formate(self, str_input_date: str) -> tuple

this function Would take the string input and covert into a int tuple:(year, month, day)
