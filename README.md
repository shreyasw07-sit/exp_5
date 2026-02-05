# exp_5_shreyas
Name: Shreyas Wani
Comprehensive Study of Dictionary Operations in Python
Experiment 5 
Name: SHREYAS WANI
PRN: 25070123131

1. CONCEPTUAL OVERVIEW

A Dictionary in Python is a powerful, built-in data structure that stores data in Key:Value pairs. Think of it like a real-world dictionary where the "word" is the key and the "definition" is the value.

Core Properties:

Ordered: As of Python 3.7, dictionaries maintain the order of items.

Mutable: You can change, add, or remove items after creation.

Unique Keys: No two keys can be identical; duplicates overwrite previous values.

2. PROGRAM-WISE ANALYSIS

Below is the breakdown of every code implementation from your experiment, explained by its functional intent.

I. Initialization and Basic Access

The most basic way to define a dictionary is using curly braces {} with keys and values separated by colons.

Python
# Program 1: Defining a Dictionary
thisdict = {"brand": "ford", "model": "mustang", "year": 1964}
print(thisdict)
Purpose: Initializes a set of related data under a single variable.

Accessing Data: You retrieve a value by referencing its key name.

Example: thisdict["brand"] returns ford.

II. Handling Overwrites and Length

If a dictionary is created with duplicate keys, Python does not throw an error; instead, it updates the key with the last value provided.

Python
# Program 3 & 4: Duplicate Keys & len()
thisdict = {"brand": "ford", "model": "mustang", "year": 1964, "year": 2020}
# Result: {'brand': 'ford', 'model': 'mustang', 'year': 2020}
Observation: The len() function counts total key-value pairs. Here, it returns 3 because the duplicate year was merged.

III. Modification: Updating and Removing

Dictionaries allow for dynamic changes during runtime using specific methods like .update() and .pop().

Python
# Program 5 & 7: Update and Pop
car.update({"color": "red"}) # Adds new key 'color'
student.pop("branch")        # Removes the key 'branch'
Update Method: Merges a new dictionary or iterable into the existing one.

Pop Method: Removes the specified key and returns the value.

IV. Case Sensitivity in Keys

Python dictionaries are case-sensitive. A key named "book" is different from "Book".

Python
# Program 8: Case Sensitivity
products = {"pen": 10, "book": 50, "pencil": 20}
products["Book"] = 55 
# Result: {'pen': 10, 'book': 50, 'pencil': 20, 'Book': 55}
Insight: Notice how the dictionary now contains both "book" and "Book".

V. Advanced Logic: Safe Retrieval and Analytics

These programs demonstrate how dictionaries function in real-world application logic.

Python
# Program 10: Safe Access with .get()
marks = {"A": 85, "B": 6, "C": 90}
print(marks.get(name, "Student not found")) # Prevents KeyError

# Program 12: Finding the Maximum Value
topper = max(marks, key=marks.get) # Finds the key with the highest value
.get(): This is a "safe" way to access data. If the student name doesn't exist, it returns a custom message instead of crashing the program.

max() with Key: By setting key=marks.get, Python looks at the scores (values) to determine which name (key) is the "maximum".

3. SUMMARY OF KEY METHODS

Method	Syntax	Functional Description
Access	dict[key]	Accesses the value;   crashes if key is missing.
Safe Access	dict.get(key, default)	 Accesses value; returns default if key is missing.
Update	dict.update({k: v})	 Adds or modifies pairs in bulk.
Removal	dict.pop(key)	  Deletes the specified key.
Type Check	type(dict)	 Confirms the object is a <class 'dict'>.
