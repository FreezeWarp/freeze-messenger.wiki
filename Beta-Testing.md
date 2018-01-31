FreezeMessenger is now welcoming beta testers. As of Beta 3, most functionality is stable to a point that very few bugs are encountered as a result of light or automated testing. As a result, anyone reading this is welcome to help beta test. There are two ways you can do so:

1. [Login to the test server](https://messenger.josephtparsons.com/) and try to break things. If you do break things, or any part of the application behaves in a way that you believe is counter-intuitive or wrong, either send a private message to the "admin" user of the test server, send an email to josephtparsons@gmail.com, or [post an issue in Git](https://github.com/FreezeWarp/freeze-messenger/issues).
2. Download and install FreezeMessenger on your own server. In practice, there are many configurations of hardware that we would like to support but simply can't reasonably test; odds are, the combination of caching, databases, and server software you use is different than the ones we primarily use, and you will likely encounter bugs we haven't. Again, report them by private messaging the admin user on the test server, sending an email to josephtparsons@gmail.com, or [posting an issue in Git](https://github.com/FreezeWarp/freeze-messenger/issues)

### Hotspots
Right now, the following functionality would be best targeted for testing:
1. Logging in with different social media accounts.
2. Following many different rooms (from the "All Rooms List"), and observing how well new message notifications to different rooms come in.
3. Use FreezeMessenger on Android, iPhone, and Internet Explorer 11. None of these platforms are well tested, but should be supported. Additionally, try using push messaging on Android.

### Expected Behaviour
Note that the following is generally expected behaviour:
1. If you follow a room, you may not be notified of new messages in it for a few minutes.
2. If push messaging is enabled, the program may occasionally stop working -- for instance, you will stop receiving messages in open rooms. If this happens, simply refresh the program. (Push messaging should be stabilised by Beta 4, at which point bug reports on it will be welcome.)