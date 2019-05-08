![](http://mingersoft.com/blog/wp-content/uploads/2011/03/Suboptimal-Ping-Test-Result.png)

# In general...

If you get a "reply" line from the address you're pinging, then it's able to communicate on your network. Note that devices don't HAVE to reply to pings, so we're kinda lucky pinging is enabled.

# In Windows

* hit [windows key]-[r] to bring up the "run" prompt
* type 'cmd' and hit enter
* type 'ping -t 192.168.29.1' (or whatever the appropriate address should be)

note if you don't use the '-t' flag, it will only try 4 pings and then stop

# In MacOS/Mac OS X

* hit [command key]-[spacebar] to bring up the spotlight search prompt
* type 'terminal' and click the result with the "black screen" icon
* type 'ping 192.168.29.1' (or whatever the appropriate address should be)

