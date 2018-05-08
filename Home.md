Welcome to the aide_gui wiki!

# Design

The GUI should be able to inspect what designs aide_draw can draw, and which aide_design can design and auto-generate the relative GUI buttons based on the parameters in the YAML aide_template provides.
The overall flow of the AIDE plugin's GUI should be intuitive and simple. There are three distinct tasks that the GUI aids in:
1. Initiating designing of the plant by soliciting parameters from aide_template YAML
2. Dynamically create fields based on inputted YAML
3. Collect inputs from the user and compile into YAML file to be sent to aide_draw

In one sense, the GUI does the same thing over and over again. It creates a button, prompts and collects data from the user, calls the relevant function with said data, and returns the result. 

Here is a link to the aide_gui design flowchart:
https://docs.google.com/drawings/d/1DvweosPbFcHC5EBA8NyRszKYvKysmAvs3Xz85_tdB_k/edit?usp=sharing