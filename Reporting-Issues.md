# Getting Issues Fixed

Roblox does not support Linux and has not sanctioned this project. Because of the Wine project, it is now possible to install Roblox on Linux. Despite this, you will likely run into issues when playing.

## Duplicate bugs
Filing useful bug reports is important for troubleshooting issues. If you are having an issue, please provide as much detail as you can about what you were doing & what the issue is so we can isolate whether the issue is because of Roblox, Wine, or the Roblox Linux Wrapper script.

## Information needed in a bug report

In order to even have a chance of fixing issues, we need to know what's causing the problem. **Please include the following in any issues you open, or it will be closed as lacking information!**

### Wine Version

Wine is very dynamic, volatile code - hefty changes are made almost every version. Roblox Linux Wrapper currently requires the 7.0 branch of Wine. When posting issues on the issue tracker, please tell us what Wine version you are using.

You can find the Wine version of your system by running the following in a terminal:

```
wine --version
```

### Roblox Linux Wrapper version
Roblox Linux Wrapper is also very volatile, and updates are released very often. Please check for updates frequently, and **make sure you are on the latest version of the wrapper** before submitting any issues!

You can find the RLW version by running:

```
rlw --version
```

or `./rlw --version` if you cloned via Git.

### Operating System Version
Same with the above. Knowing the OS distro + version can help us eliminate system-specific bugs and give the best possible support.

### Desktop Environment
Letting us know what desktop environment you are using will help with troubleshooting issues.

### Window System
Many Linux desktops are transitioning to using Wayland in place of X11. If you know which of these you are using, please post this in the error report.

### Graphics card model and driver used
Roblox requires 3D graphics to run. Implementations vary between different graphics card models, and can be the deciding point for whether your game runs or not.

#### Posting Error Logs
As for posting error logs - if you have a very large error log you wish to post, please submit the error log in a pastebin such as GitHub's [Gist](https://gist.github.com/), and paste a link to it in your issue. This prevents long logs from clogging up the issue tracker comments.

### Issue Hijacking
If you are having a problem, please do not comment on another thread unless you are fairly confident that the issue you are having is the issue mentioned in the original bug report. While we do understand mistakes may be made, it helps us greatly to have issues maintained in separate issue threads, so that we can manage each individual issue easily. For example, if an issue states "Game crashes five seconds into game", do not comment saying "My computer restarts when I play Roblox!!!", as this does not help us fix it. Additionally, old issues that are closed can be reopened in the event that it resurfaces. If you find that an issue is closed, please do not post to it unless the issue you are having is identical to the reported issue. Help us help you by making our jobs easier! :)

Thank you for your cooperation!
