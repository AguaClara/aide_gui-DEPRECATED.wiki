Welcome to the aide_gui wiki!

# Design

The GUI should be able to inspect what designs aide_draw can draw, and which aide_design can design and auto-generate the relative GUI buttons.
The overall flow of the AIDE plugin's GUI should be intuitive and simple. There are three distinct tasks that the GUI aids in:
1. initiating designing of the plant.
2. start drawing the plant from either the designed JSON or another one someone sent
3. start documenting the plant (choose a template/type of document, and send request off to aide_document.
In one sense, the GUI does the same thing over and over again. It creates a button, prompts and collects data from the user, calls the relevant function with said data, and returns the result. The more abstractly you can define these tasks, the less replication you will have.

Here is a link to the aide_gui design flowchart:
https://docs.google.com/a/cornell.edu/drawings/d/1Wx0-HbvOSo6qYDUNG_nqSEbtwN5-B-4QEhm20BV67jw/edit?usp=sharing
