This software is not being developed with the best process possible.  However I did remember a few months ago that I had some test data.
Ten or 20 years ago I downloaded about 6000 MIDI files from the old classical MIDI archives, now just Classical Archives.
Here are some statistics from today:
I test with 6277 classical music MIDI files.  About 50 or 60 addition files had errors reported by musescore, and were abandoned as test vectors.
The way I test is to do a "round-trip" conversion:
miditext --midi prelude.mid --textmidi prelude.txt
textmidi --textmidi prelude.txt --midi preludeB.mid
miditext --midi preludeB.mid --textmidi preludeB.txt
diff -s prelude.mid preludeB.mid
diff -q -bBw -s prelude.txt preludeB.txt

The text files be exactly the same because from the first textmidi file TextMIDITools is control of file format.
So far my fixes of defects have been prompted largely by a fail of the text files to compare true.
The MIDI files might not compare exactly.  The last time I looked at differences, they were due to
differences in the handling of running status.  
Today the results were:
4264 MIDI files differ
2907 MIDI files are identical (about 40.5%)
0 textmidi files differ.
7171 textmidi files are identical.
I have trouble making the files add up.  I can do sorts and uniq's over and over and
get these numbers.  The test is actually run by 8 concurrent scripts in order to get threaded and
complete sooner.  These files have 7171 command lines that run a test script that performs the above round-trip test.

A separate test uses the miditext --lazy option on files that have about 100% rigid values.
From 168 files
128 midi files differ
40 midi files compare identical
102 text files differ
66 files are identical

When I have time I will look into some of the differences.

----------
As of late 2024, the tests performed prior to a release being uploaded are as follows:
1. A script called roundtriptests.bash is run.
This script performs round-trip tests on 5106 MIDI files:
  a. Use miditext to conver the file to textmidi text language.
  b. re-convert the textmidi file to a MIDI file and compare to the original.
  c. re-convert the second MIDI file to textmidi and compare the two textmidi files.
These tests only pass if the comparisons are EXACT.  
  In addition, lazy-mode conversion with miditext is performed on 49 files to compare exact.
  Lastly, midi text is used to generate simple continued fraction rhythms, and those pairs of
  files must compare exact.

About half the files use running status (drop repeated status bytes) and half don't (they always
give the MIDI status byte).  To pass the test on the non-running-status files, 
textmidi is used with its option "--runningstatus never" 

There is a short test called "chorded.com" which has special test cases of LAZY-mode
chords and ties to slightly stress the chord feature of LAZY mode.

Lastly, a script called textmidicgmtest.bash :+
1. Uses textmidicgm to generate a random form
2. runs textmidiformedit.py to examine the new form file
3. Uses textmidicgm to generate the textmidi file from the random form file
4. Uses textmidi to convert the textmidi file into a MIDI file
5. Uses musescore to examine the MIDI file
6. Uses timidity++ to play the MIDI file.

This last test is not detailed and would only reveal gross failures.
