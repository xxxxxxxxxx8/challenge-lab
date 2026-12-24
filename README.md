# challenge-lab

Two capture-the-flag challenges. Somewhere inside each one hides a piece of text called the flag. Find it and you have won.

| Challenge | Topic | The story |
| --- | --- | --- |
| [The hospital server](Hosiptal_psiko) | Disk forensics | A clinic's main server died out of nowhere. You get its disk. The flag comes in three parts. |
| [Git History 101](GIT_CHALLANGE) | Git | A tiny project whose author was careless. A warm-up. |

## The hospital server

```sh
git clone https://github.com/xxxxxxxxxx8/challenge-lab.git
cd challenge-lab/Hosiptal_psiko
unzip challange.zip
```

You now have a 200 MB disk image and a note with the story. The flag looks like `VoidBox{...}`.

If you have never opened a disk image before, these are good places to start:

- [The Sleuth Kit](https://www.sleuthkit.org/sleuthkit/), command line tools that list and recover files, even deleted ones
- [Autopsy](https://www.autopsy.com/), the same with windows and buttons
- [CTF Field Guide on forensics](https://trailofbits.github.io/ctf/forensics/), a short introduction by Trail of Bits

No hints here. The server's heartbeat depends on you.
