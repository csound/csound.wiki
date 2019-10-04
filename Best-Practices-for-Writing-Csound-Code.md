This is working document to describe suggestion to write readable Csound code and keep up with good coding culture.
Please feel free to edit or add more important topics

## Variables, naming conventions

* Use meaningful names for the variables, after the small letter of type, use uppercase letter and CamelCase for longer words to make it understandable

`aLeft, aRight pan2 aWhiteNoise, kPanning`

instead of

`a1, a2 pan2 af13, kdrp`


* Use uppercase or underscore to make variable names more meaningful:

`gS_files[] directory`  or `gSFiles[] directory`

instead of

`gSfiles[] directory`


## Suggested structure of orchestra ( -  definitely a matter of discussion!)

(must be worked out better)

in order:

System constants (kr, ksmp etc)

UDO-s

Global varaiables

Channels

Instruments

## Suggeted structure of score

?? do we need it?



## Instruments and blocks

* Use meaningful instrument names rather than numbers. You can add also a number, after the name, separated with comma, if needed

`instr bell, 12`
...
`endin`


*  transform p-field numbers into meaningful i-variables:

`iMidiPitch = p4`
`iVolumeDb = p5`
`aSine poscil ampdb(iVolumeDb), mtof(iMidiPitch)`

        instead of

`aSine poscil ampdb(p5), mtof(p4)`

* use indendation to make blocks visible.  in the springer book, victor suggested to indent the instrument code by one space, and i use it since  then.  also i think spaces are preferable to tabs, because tabs can be 
different in each editor, but spaces are not (if you use the proper  font). so:

instr Trigger
  if ...
   do something ...
  endif
endin


* Use user defined opcodes as much as possible (look at steven's code 
for live csound).
compare
        giBeats loadSample("beats.wav")
to
        giBeats ftgen 0, 0, 0, -1, "beats.wav", 0, 0, 0
(where loadSample is defined as
        opcode loadSample, i, S
         S_file xin
         iNum ftgen 0, 0, 0, -1, S_file, 0, 0, 0
         xout iNum
        endop

etc

