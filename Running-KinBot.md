# Running KinBot and pes

Write an input file (for example `input.json`, see [Input file and keyword index](Input-and-Keywords)) and run
KinBot from the directory that contains it.

To search for the reactions of one well:
```
kinbot input.json
```

To explore a full potential energy surface and not just one well (requires `"pes": 1` in the input):
```
pes input.json
```
In this mode a subdirectory is created for each well, and KinBot runs in each of them; `simultaneous_kinbot`
sets how many run at the same time. If one or more wells have already been explored, start pes from the parent
directory, with the subdirectories named after the chemid of the corresponding well.

Both can be restarted in the same directory, see [Restarting](Restarting-KinBot-or-pes). To post-process a
finished or partial PES without submitting anything, see [The no-kinbot mode](The-no-kinbot-mode).
