# Modes of Running: KinBot and pes

To run KinBot, go to the directory where the input file is (called for example input.json) and write:
```
kinbot input.json
```
To explore a full PES and not just one well, run
```
pes input.json
```
In this mode separate subdirectories are created for each well, and KinBot is running in each of them. If already one or multiple wells are explored, pes needs to start from the parent directory and the directories need to be renamed to the chemid of the corresponding well.