**Overall**

Declarations use strong, weak, retain and copy correctly. Look for possible retain cycles and fix them as appropriate.
In SWIFT, declarations are implicitly strong. Use of var and let are used correctly.
Edge cases are handled in code, Be wary of weird stuff. Code that feels weird or is not well understood could have bugs or unknown edge cases.
Errors are logged and raised to the user as needed.
Modules are encouraged, especially with in apps with extensions.

**Code Documentation**

Code documentation is at an appropriate level of detail throughout the app. Too many comments is a code smell and indicates that a given function or procedure is too complicated.
Source code files (.m and .h) have functions arranged in a logical grouping and order, #pragma mark statements are helpful.
There are not header files in SWIFT, so files should be arranged in a logical manner. There should be separate extensions for each protocol that a class implements.
All custom delegates use protocols and are documented.
Function, property, variable and controller names are meaningful. Simple names (e.g. i, x, y) are for iterators only.
Apple doc style comments are recommended. The VVDocumenter plugin for XCode makes it easy to add comments.

**Logging and Analytics**

Recommend using CocoaLumberjack as a logging framework.
Recommend using Crashlytics as a crash reporting framework only. Not recommended for logging.
NSLog is should not be used in release builds. It can reveal URLs and data that is useful to hackers.CM logging handles this. If not using CM use compiler directives with CocoaLumberjack configuration.
Log statements and selected levels are useful (Error vs verbose vs info, etc.)
Secret/private data is NEVER written to logs. Never ever.
Analytics are captured for needed app activity. CM captures app start/stop and some network calls by default.

**Network Traffic**

Recommend using AFNetworking to assist with network calls. Version 2.5.1 and earlier have a security exposure, use version 2.5.2 or greater
Aggressive cache policies (NSURLCache) are used for web content to manage data usage.
Be wary of complete URLs compiled into code; Use Constants or configuration instead.
We recommend using a base URL as either a constant or configuration value. If using CM, then setup the base URL as a server setting. E.g. base URL is a constant, relative URL is compiled into code. Base URLs change between development environments but relative URLs are typically the same.
Any development code for allowing invalid certs has #if TARGET_IPHONE_SIMULATOR compiler directives around them. Very Important.

**String Literals VS NS_ENUM VS Constants VS #define**

Be consistent within the app.
Use of NS_ENUM and NS_OPTIONS are recommended.
Use constants instead of #DEFINE for compiler/IDE type safety.
String constants should be declared as NSString * const foo = @“bar”;
Use inline functions instead of macro functions:
static inline CGFloat width(UIView *view) { return view.frame.size.width; }
is preferred over

#define WIDTH(view) view.frame.size.width

**View Controller Lifecycle**

View methods such as viewDidLoad:, viewWillAppear: are used correctly.
didReceiveMemoryWarning is handled in either the app delegate or in the view controllers to release memory.
All notifications and KVO observers are removed/cleaned up (usually in dealloc)

**Storyboards and Auto-Layout**

The app uses storyboards and auto layout throughout. See Overall App Architecture section for why.
Universal storyboards should be the default now. Size classes should be used too.
XIB files are OK for functionality that is not possible or difficult in storyboard. This is rare, there are less of these scenarios as XCode improves.
Avoid adding constraints in code where possible. Instead, we recommend adding them on storyboard, create an outlet to it and enable/disable it instead.
Do not mix auto layout and frames for view placement. They don’t work well together.
Animate constraints instead of positions where possible. Use outlets to access the constraints.
Views have names to help with debugging. XCode will display the name instead of a memory address.
Give each scene a storyboard id. Use storyboard ids for state restoration, helps with debugging.
Consider “User Defined Runtime Attributes” instead setting values in viewDidLoad:. This reduces the need for an outlet for just settings vs real business logic.
App Delegate

Code is reasonable, handles schemes, push notifications, local notifications, and in and out of context correctly (E.g. stops/starts location monitoring, background transfers, timers…)
App delegate methods are called correctly and balanced. E.g. timers that are disabled in applicationWillResignActive: are enabled again in applicationDidBecomeActive:.
URL Schemes are handled correctly (if applicable)

**Data Storage**

The correct data storage method is used for the size and type of the data. The options include NSKeyedArchiver (plist), json files, core data etc.
Data is stored in the correct location (Documents, cache, etc.) on the device. The documents folder is backed up and restored where the cache folder can be cleared. See the Apple App Backup Best Practices for more details.
IMPORTANT: Any data that could be required for legal hold should be saved in the Documents or Library folders to ensure it's backed up.
Appropriate data protection levels are used for the risk of the data.
The iOS State Saving and Restoration process should not be used to save data. It should be for saving app state only and your app should retain data elsewhere. E.g. the zoom level is state, the map location is data.
Other

Use NSUInteger instead of int for compatibility between 32-bit and 64-bit targets.

**SWIFT Notes**

SWIFT doesn't support compiler directives for DEBUG vs RELEASE builds.
SWIFT doesn't support error trapping.