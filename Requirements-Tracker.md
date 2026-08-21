# Audio and Notes
| ID | Status | Notes |
|----|--------|-------|
| A1 | Met | Notes labeled as e.g. "D4" using CDEFGAB + octave inside of eighth note in GUI |
| A2 | Met | Notekeeper successfully stores 12 notes and pops the front (oldest) one |
| A3 | Met | Mode over 30 samples, majority-non-silence check in place |
| A4 | Not Addressed | Volume threshold and sample count are hardcoded; no settings JSON exists |
| A5 | Met | Notes only added when interpretation detects a change from last note |
| A6 | Met | Silence resets last_note, preventing duplicate continuous entries |
| A7 | Met | A quarter-note rest symbol is displayed when listening |

# Songs
| ID | Status | Notes |
|----|--------|-------|
| S1 | Met | songbook.json exists and is loaded at startup |
| S2 | Partially Met | check_played_notes tests ±1 octave variants, but changes need to be made to allow for different keys |
| S3 | Met | All current songs are 4–7 notes; no code enforcement |
| S4 | Met | Song title is pushed to notekeeper on recognition |
| S5 | Met | Audio playback and song title information implemented per song. |

# Performance, Device & Project
| ID | Status | Notes |
|----|--------|-------|
| P1 | Failed | Video recordings show an average delay of 362.5ms between the note starting to be played and it being displayed |
| P2 | Partially Met | Songbook pre-loaded; blocked on A4 (settings JSON not yet implemented) |
| P3 | Met | OcarinaOS image installs the program as a on-boot service |
| P4 | Met | OcarinaOS is produced via BitBake and Jenkins with Ocarina Listener and OcarinaGUI prepackaged |

# OcarinaOS
| ID | Status | Notes |
|----|--------|-------|
| O1 | Met | OS successfuly boots on RPi Zero 3B+ in between 20 and 24 seconds based on testing. |
| O2 | Met | System issue, motd and distro info successfully overriden |
| O3 | Met | User is able to interface with the OS via serial, and system properly initializes the SSH server |
| O4 | Met | OS loads all modules before allowing for log-in and initializing the program service |
| O5 | Met | Kiosk mode successfully implemented and displaying OcarinaGUI |
| O6 | Met | OS boot timed manually to around 24 seconds |

# Display
| ID | Status | Notes |
|----|--------|-------|
| D1 | Met | Played notes are displayed as colored eighth notes with their pitch and octave, listening state displayed as a quarter pause |
| D2 | Met | Each note has its own pitch, octave, and color displayed. |
| D3 | Met | Touch screen gets successfully binded to device, and OcarinaGUI responds to touch inputs wherever required. |
| D4 | Partially Met | Info menu created, but lacks full implementations as described. Settings menu not yet implemented. |
| D5 | Met | IP currently queried, versions are shown alongside commit hash. |
| D6 | Not Met | No settings menu functionality is yet implemented. |
| D7 | Not Met | See above. |