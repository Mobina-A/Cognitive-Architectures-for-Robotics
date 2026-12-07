# Cognitive-Architectures-for-Robotics

This coursework project uses UML to model the cognitive architecture of **A-19**, a home-assistance robot that supports an older adult with floor cleaning and meal preparation. It covers Topic 3 of the [assignment brief](Assignments_2024.05.02.pdf).

The architecture connects sensor inputs, 3D mapping, path planning, and robot control with task-specific decisions. While cleaning, A-19 uses its assessment of an object's fragility to decide whether to move it, ask for help, or change its route. During meal preparation, A-19 uses recipe scripts to plan tasks such as mixing, cutting, and cooking, with a state for requesting help.

## Diagrams

| Diagram | What it shows | PDF | Editable source |
| --- | --- | --- | --- |
| Component diagram | Cloud-based and on-robot components, including sensor interfaces, adapters, computational modules, and publish–subscribe links. | [View PDF](Component%20Diagram.pdf) | [Draw.io](Component%20Diagram.drawio) |
| Activity diagram | The workflow from robot setup and task selection through cleaning or cooking, assistance requests, and shutdown. | [View PDF](Activity%20diagram.pdf) | [Draw.io](Activity%20diagram.drawio) |
| Cooking state machine | Ingredient and utensil checks, recipe execution, arm and end-effector movements, and help and error states. | [View PDF](State%20Machine_Cooking.pdf) | [Draw.io](Cooking.drawio) |
| Fragile-object state machine | Tool selection and handling, fragility assessment, and decisions about how to continue cleaning. | [View PDF](State%20Machine_Frragile%20Object.pdf) | [Draw.io](State%20Machine_Frragile%20Object.drawio) |
