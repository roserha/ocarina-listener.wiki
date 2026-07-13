This is where the requirements are more organizedly laid out to aid in facilitating understanding of which aspects of the project are essential for development.

# AUDIO AND NOTES
* **A1** - notes should be kept track of by labeling it by its pitch in CDEFGAB scale, and its octave
* **A2** - played notes should be kept in a dequeue structure, heretoafter called the notekeeper, wherein new notes come in, and after 12 notes, the oldest played note will get discarded
* **A3** - notes should only be added to the notekeeper if the program is confident that the user played the specific note - a process heretoafter labeled interpreting the note. this confidence shall be ascertained by getting the mode of the estimated note over a collection of note samples through which the majority is not silence. 
* **A4** - the user must be able to finetune certain parameters of this algorithm by changing an internal json file that lists the threshold of volume to differentiate between silence and notes, and how many note samples it takes to interpret said note, to easily fine-tune their settings dependent on their setup and instrument
* **A5** - notes should only be added to the notekeeper if the interpretation is successful in determining that a new note was indeed played - whether it be a different pitch or not.
* **A6** - the program shall never add multiple instances of the same continuous note. for the user to add two entries of the same exact pitch, there must be a registered period of silence.
* **A7** - the user must be made aware when the program is still interpreting the note that the user is playing, and how confident it is settings, and when the program is awaiting a new note.

# SONGS  
* **S1** - songs should be explicitly named and kept track of on a json file heretoafter called the songbook
* **S2** - songs in the songbook shall be recognizable by the program independent of octave or key played
* **S3** - songs should have between 3 and 12 notes, inclusive on both bounds
* **S4** - songs must always have a title for the notekeeper to display
* **S5** - when a song is recognized by the notekeeper, an audio snipped of said song shall be played, dependent on if that information is included for the recognized song within the songbook

# PERFORMANCE, DEVICE & PROJECT
* **P1** - program shall not take more than 100ms to have a single note sample for the notekeeper when being ran on the chosen device
* **P2** - external variables and songbook songs must be loaded before the program readies its execution, as to not bog down processing time during main functionalities
* **P3** - project must be able to have a service installed on its host machine where the program automatically starts on boot
* **P4** - project must be able to generate an os image where the service, program and i2c microphone firmware configurations are already installed

# OCARINAOS
* **O1** - operating system shall be able to be bootable in the chosen device
* **O2** - operating system shall be identifiable as itself, with no references to the utilized base distros
* **O3** - user must be able to log in either through serial communication or secure shell
* **O4** - operating system must be able to properly initialize itself and all its modules such that, upon boot finalization, the program is ready to be executed by its service
* **O5** - operating system shall be able to boot into a graphical kiosk mode and show a window with the new graphical user interface
* **O6** - boot time shall not exceed 30 seconds

# DISPLAY
* **D1** - user must be able to visualize all necessary information, such as past notes played and current listening state
* **D2** - played/past notes must be able to be distinguished by having them be clearly labeled
* **D3** - user must be able to interact with the graphical user interface (gui) by utilizing the touch screen
* **D4** - gui must have an information and settings panel to display additional information
* **D5** - information panel must contain current ip address and versions of installed software (os, gui and listener)
* **D6** - setings menu must have the ability to control system volume, display brightness, listener fine-tuning parameters (that are applied the next boot) and wifi connectivity
* **D7** - on the settings menu, there shall be a simple circle colored either red or green that quickly displays if there is a wifi connection or not
