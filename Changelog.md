#1.5
October 2023
## Breaking Changes
* Removed dependency on [platform-js](https://github.com/bestiejs/platform.js). This is now optional
and platform details can be passed in as an argument in the constructor.
## Bug Fixes and Enhancements
* Made the constructor arguments <code>window</code> and <code>document</code> optional, removing browser dependency.
* Removed inline source maps, so agent code is considerably smaller.
