Ran this test back in 2013 / 2014.
What is Skype doing when idle? I use an app called Little Snitch on OS X and I wasn't too surprised at what I found. 

Over 300 outgoing connections on hundreds of different ports to MS servers. Many IP based so they don't have a name attached to them. A handful being their own DNS servers. I blocked EVERY outgoing connection excluding connections on port 80 and 443 and Skype still works. I suspect all these connections effect client performance. More testing needed.

[[/img/SkypeOutgoingConnections.png]]