# Variable
* id: ***str***
* _name: ***str***
* _gender: ***str***
* _birthDate: ***tuple***
* _deathDate: ***tuple***
* _familyList: ***list<Family>***
* _parentFamily: ***Family***

# Function
## __init__(self, id: str, husband = None, wife = None, married: str = None, divorced: str = None, children_list: list = []):

This is the class for Family. <br>
id is the only variable that is required. If other variable does not exist, it would return None <br>
***type of husband and wife would be in Individual***<br>
***type of each element in children_list is Individual***<br>
If children does not exist, it would return an empty list <br>
    
***all date value are passed in as str, and saved as tuple with formate (year, month, day)***<br>

all get and set would not display here.<br>

## add_children(self, child) -> None

This function would add one kid into the children list

## change_date_formate(self, str_input_date: str) -> tuple

this function Would take the string input and covert into a int tuple:(year, month, day)
