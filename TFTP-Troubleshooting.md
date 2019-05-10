_Note: For other TFTP troubleshooting not specifically related to recent tmo-protection developments, see also [the general Troubleshooting wiki page](Troubleshooting)._

# The TFTP server may literally not exist in the most recent tmo firmwares

Quoting/paraphrasing from another source:

> **If ~~accessing the mini-CFE webserver~~ connecting to the router via TFTP doesn't work at all for you...**  
> You are experiencing the effects of a locked firmware...
> You have to change Guides.
> Directions for rolling back to AC68 after AC1900 rollback: ["From AC1900 To AC68U After Revert" Google doc](https://docs.google.com/document/d/1NsZMONmJ70zMmoAKKQJXbTVKytaPJptWTpqih1TD5n8/edit?usp=sharing). We call this the Google Doc. Guide. 

> **What is wrong with the T-Mobile 3199 firmware**  
> The Cellspots are USUALLY now shipped out with firmware 3199, that makes it harder for you to downgrade that firmware. Sometimes you get lucky with the above steps, sometimes you don't.
> This is also caused if you have a converted a Cellspot -TM-AC1900 to RT-AC68U, that did not do the MTD5 commands, and attempted to do a firmware update past 3.0.0.4.384.20308.

# Thoughts/related issues

The magical "google doc guide" has an "Ideas" section near the top that has some relevant ideas I was also thinking about...

* Did Asus remove the ssh daemon?  If not, maybe it is easiest to just start it.  Two possible ways:
* Remap the “Diagnose” button to start the daemon
* Figure out what PUT/POST is used when someone uses the Web UI to enable ssh on a router that simply lacks that portion of the web interface.

I have several additional thoughts...

* Is the TFTP server **really** gone from rescue/recovery mode?
  * That seems like a nightmarish support scenario for their refurb handlers
  * I'd like to believe it just "moved". Maybe it's on a different subnet. Or a different IP on the same subnet. Or both. Or maybe it will only accept incoming connections from one specific IP address? This could use more looking into, esp because of the next point:
  * I can't remember where I saw the post now, but I definitely saw someone recount their history attempting to send 1703 over via TFTP or miniCFE and it failed like 10 times in a row and then worked on the 11th try. *shrug*
* If Merlin's 384.10_2 release is any indication, the ping-hijacking exploit won't work as-is with the most recent firmware releases because `\n` characters seem to be proactively removed now. 