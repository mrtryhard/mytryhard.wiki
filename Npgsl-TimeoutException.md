## Description
If you're experiencing issues connecting to your Postgresql database through Npgsql, you might want to first look your Postgresql logs in `/var/log/postgresql/postgresql-x.x-main.log`. If you do not see any connection attempt from your webapp, and you get some **TimeoutException** coming from `Open()` method (or really close of it), then it might the one.

## The culprit
The bug apparently occurs in `System.Net.Sockets.Socket.DoConnect()`. It is not working as expected on Linux on rc1. 

## The solutions
### Upgrading to RC2 
If you got guts, go ahead and upgrade to rc2. On my end, it was truly hard, and there was too much change involved to be worth it. 

### Replacing System.Native.so 
See [this issue](https://github.com/dotnet/corefx/issues/4631) for a more detailed discussion.  
If you want to see the solution fast, try to find **PeteX**'s 17 Dec 2015 comment. Be aware it only works for Ubuntu 64 bits Trusty. Otherwise, you need to compile it yourself. 

 