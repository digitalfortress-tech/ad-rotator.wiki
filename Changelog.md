**v2.2.1 (Feb 11th 2020)**
- Pause Rotation on hover
- Add `resume()` method to api

**v2.1.0 (Feb 7th 2020)**
- Add `remove()` method to api
- deprecate static config option
- Add `newTab` config option to allow opening advertisements in a new tab
- Add possibility to update configuration options post instantiation.

**v2.0.0 (Feb 6th 2020)**
- major refactor of api
- enable injecting new advertisements
- added api methods `destroy()`, `add()`
- rewrite sequential rotation logic
- clean up and remove global variables
- deprecate debug flag
- update `start()` api to be the only entry point for rotation
- update error generation mechanism
- permit multiple isolated instances of adRotator on the same page


**v1.1.0 (Feb 5th 2020)**
- add methods to pause, restart rotation
- add method to destroy, start rotation
- force static flag if only 1 advertisement provided
- Allow injecting new Ad item

**v1.0.5 (Feb 4th 2020)**
- Fix Travis CI
- Update Readme.md

**v1.0.0 (Feb 3rd 2020)**

- Initial release
- Rotates advertisements
- Supports dynamic/custom adverts