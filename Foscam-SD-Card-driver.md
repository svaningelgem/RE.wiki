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
  * dd if=/dev/mmcblk0 of=out.dat
- Drive is not encrypted (movies can be found on it as-is).
--> Next step: create a drive on Linux, format it as mkdosfs & dump it. Compare the headers.

2017-09-05:
- Creating a 16G msdos FAT32 disk on Linux:
   * dd if=/dev/zero of=msdos.fat bs=1000000 count=16000
   * mkdosfs msdos.fat (need dosfstools for this)
- Found the device driver project I knew before again: https://github.com/dokan-dev/dokany/releases
  This one should be OK to create a device driver which is capable of mounting the filesystem of the SD card.
- Seems like the first 512 bytes on the Foscam SD card are something else. There are not merely 0's, so maybe it's something important... I don't know. Next try would be to strip these first bytes off and try to mount it then.

==> Ok, found it: mount -o loop,offset=512 out.dat /mnt
So it's a basic fat32 filesystem, with the first 512 bytes something else.