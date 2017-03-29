# Project files
To make project files the most accessible to all kinds of users, it probably is the best to use a zip-format.

## Code snippet
Python has the `zipfile`-module for these kind of jobs:
```python
from zipfile import ZipFile

with ZipFile('project-1.zip', 'r') as zipfile:
	with zipfile.open('METADATA.txt') as mfile:
		# Read from the zip file
		print(mfile.read())

with ZipFile('project-1.zip', 'w') as zipfile:
	# Write to file in zip
	mfile.writestr("hw.txt", Hello World")

with ZipFile('project-1.zip', 'w') as zipfile:
	# List the files in the zip
	print(zipfile.namelist())
```

## Proposed file structure
```
example.zip
|
+-- script.py       The script file
+-- image.jpg       The captured image
+-- METADATA.txt    Author, Creation Date, etc.
```