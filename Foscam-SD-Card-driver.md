Going to write down my ideas about the SD Card here.

Foscam is a camera (in & outside) which has the possibility to add an SD Card into a slot.

However this is proprietary. Partially I would think, because at least it can't be mounted in neither Windows nor Linux.
You could go to the user interface & "mount" it (start an FTP service on the camera).


My ideas are:
- the camera is based on a Linux/Android model (why re-invent the wheel right?)
- maybe the drive is encrypted by a default password? (can't be multiple ones as you can have multiple logins).

2017-09-04:
- Got a few movies on the disk.
- Dumped the SD Drive and it looks a lot like a FAT32/mkdosfs filesystem. Probably they just zeroed the first bytes on the disc and loaded these always by default in memory. Maybe based on the drive telemetry they or so? I don't know yet.
- Drive is not encrypted (movies can be found on it as-is).
--> Next step: create a drive on Linux, format it as mkdosfs & dump it. Compare the headers.