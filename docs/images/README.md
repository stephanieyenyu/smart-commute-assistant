Diagram exports and screenshots.

Required filenames, referenced by the README and docs/:

    architecture.png            <- docs/diagrams/system-architecture.drawio
    reminder-state-machine.png  <- docs/diagrams/reminder-state-machine.drawio
    er-diagram.png              <- docs/diagrams/er-diagram.drawio
    decision-flow.png           <- docs/diagrams/decision-flow.drawio
    demo.gif                    <- full commute cycle, silent, looping
    scene-household.jpg         <- rendered room, wall display and phone together
    scene-line.jpg              <- rendered close-up, LINE rich menu on first use
    scene-dashboard.jpg         <- rendered close-up, wall display at departure time

The three scene-*.jpg files are renders of a room with the running interface on the screens;
they are not photographs of an installation.

Export from draw.io: File > Export as > PNG, zoom 200%, transparent background off.
Regenerate the .drawio sources with `python docs/diagrams/gen_diagrams.py`.
