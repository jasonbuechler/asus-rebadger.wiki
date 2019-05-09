* TFTP attempts rejected with error message "Connect request failed"
  * The router must be in recovery/rescue mode to make TFTP transfers (more in [the "recovery mode" wiki page](Recovery-mode-(or-rescue-mode)))
  * Verify you know what address the router "should" be on, in recovery mode (more in [the "recovery mode" wiki page](Recovery-mode-(or-rescue-mode)))
  * Verify you can view the miniCFE webpage in a browser, at the router's address
  * Verify pings are returned almost immediately after booting the router into recovery mode (more in [the "pinging" wiki page](How-to-ping-the-router))
  * Verify you do not have a firewall (esp software/anti-malware/etc) blocking connections
  * Note the window inside which you can initiate/complete a TFTP transfer is very small. If you can't get it initiated within about 10 seconds of pings being returned, I would suggest powering it off and trying again.
  * **If none of the above apply to you, and you're sure you're doing everything right, it turns out you might be one of the unlucky few on the cutting edge of tmo's blocking efforts.  See the [TFTP Troubleshooting](TFTP-Troubleshooting) wiki page for some much more involved triage.**