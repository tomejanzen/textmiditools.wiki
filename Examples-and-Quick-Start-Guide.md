There are two example textmidi files in the code area, both preludes from Bach's Well-Tempered Clavier:

Book 1, prelude II is an example of "DETAIL" mode for textmidi language.

Book 2, prelude VI is an example of "LAZY" or brief mode.

Both have multiple simultaneous tracks.

Note that LAZY mode and DETAIL mode can be mixed in a file and in a track, by using the LAZY directive or DETAIL directive
before the textmidi code in each respective style.

To render the examples:

textmidi --textmidi prelude1_II.txt --midi prelude1_II.mid

then play the midi file with your MIDI player app.

To turn the midi file back into text in DETAIL mode, use

miditext --textmidi prelude1_II_doover.txt --midi prelude1_II.mid


To create a form file, go the the directory with the python files in the kit and type

./textmidiformedit.py

When you are satisfied with the form, use the Form Plot window's menu and its "Save" item to save a form XML file, such as nocturne.XML.
Then use textmidicgm to create a textmidi composition:

textmidicgm --xmlform nocturne.XML --textmidi nocturne.txt

Then convert the textmidi to a MIDI file:

textmidi --textmidi nocturne.txt --midi nocturne.mid

and play the MIDI file on your MIDI player.

To create a random form, use textmidicgm:

textmidicgm --random symphony.xml

render the form into a textmidi composition:

textmidicgm --xmlform symphony.xml --textmidi symphony.txt

convert the textmidi file into MIDI:

textmidi --textmidi symphony.txt --midi symphony.mid

and play the midi file on your player.


Tom Janzen
