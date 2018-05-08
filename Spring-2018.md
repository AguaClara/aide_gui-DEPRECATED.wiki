- Completed minimum viable product in Python:
  - Created dynamic fields in GUI given user-specified parameter attributes
  - Collect field values from the user (via window created on Fusion 360)
  - Add collected values into data structure which can be parsed back to YAML
  - Validate user input values in real time as values are being entered
  - Throw error message/disable "OK" key when invalid inputs found
  - Fully commented GUI code using numpy style docstrings
  - Pushed test_gui to master
  - Still need a good way to test this implementation
  - Eventually should add AIDE package to Autodesk store

- Converting to using palettes (HTML, js, Python):
  - Palette acts as a floating browser in Fusion 360, more flexible than Python version above
  - Can be displayed while the user runs commands and interacts with Fusion 360
  - Not associated with a command and do not have the same lifetime rules that a command has
  - Can display anything in a palette in any way that you want, as long as you can define it using HTML
  - Add-in and the HTML/JavaScript code of the palette are able to communicate with each other via events
  - Completely focusing on working on palettes now, js and HTML
     - Adding cards, drop-down menus, tables, making UI more attractive
  - Still need to import jinja2 through local packages, this is an issue

  