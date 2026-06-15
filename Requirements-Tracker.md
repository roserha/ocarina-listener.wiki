# REQ_TRACK

## Audio and Notes
| ID | Status | Notes |
|----|--------|-------|
| A1 | Met | Notes labeled as e.g. "D4" using CDEFGAB + octave |
| A2 | Met | Notekeeper successfully stores 12 notes and pops the front (oldest) one |
| A3 | Met | Mode over 30 samples, majority-non-silence check in place |
| A4 | Not Addressed | Volume threshold and sample count are hardcoded; no settings JSON exists |
| A5 | Met | Notes only added when interpretation detects a change from last note |
| A6 | Met | Silence resets last_note, preventing duplicate continuous entries |
| A7 | Partially Addressed | 16-segment display renders an asterisk to notify the user it is currently listening, needs fixes |

## Songs
| ID | Status | Notes |
|----|--------|-------|
| S1 | Met | songbook.json exists and is loaded at startup |
| S2 | Partially Met | check_played_notes tests ±1 octave variants, but changes need to be made to allow for different keys |
| S3 | Met | All current songs are 4–7 notes; no code enforcement |
| S4 | Met | Song title is pushed to notekeeper on recognition |
| S5 | Not Addressed | No audio playback implemented; no audio data in songbook |

## Performance, Device & Project
| ID | Status | Notes |
|----|--------|-------|
| P1 | Not Addressed | Not benchmarked on RPi Zero 2W |
| P2 | Partially Met | Songbook pre-loaded; blocked on A4 (settings JSON not yet implemented) |
| P3 | Met | OcarinaOS image installs the program as a on-boot service |
| P4 | Met | OcarinaOS is produced via BitBake |

## OcarinaOS
| ID | Status | Notes |
|----|--------|-------|
| O1 | Met | OS successfuly boots on RPi Zero 2W and 3B+ |
| O2 | Met | System issue, motd and distro info successfully overriden |
| O3 | Met | User is able to interface with the OS via serial, and system properly initializes the SSH server |
| O4 | Met | OS loads all modules before allowing for log-in and initializing the program service |
| O5 | Not Addressed | No desktop environment implemented as of yet. |

## Display
| ID | Status | Notes |
|----|--------|-------|
| D1 | Partially Met | 16-segment display currently displays the four most recently played notes and signals whether it is listening, but not when a song is played |
| D2 | Not Addressed | Depends on D1 |
| D3 | Not Addressed | Depends on D1 |