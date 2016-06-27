## Changes from 7 to 8

Proposed:
- Add test for `minlength` (#409)
- Update `<menu`> type popup (#419)
- Remove HTML Imports (#442)
- Remove script execution events (#438)

Added:
- Add `requestIdleCallback()` (#448)
- Add Web Payments (#444)
- Add Web Authentication (#443)
- Add Credential Management (#457)
- Add WebVR (#449)
- Add WebGL 2 (#456)
- Add Subresource Integrity (#412)
- Add ES6 Modules (#450)
- Add Screen Capture (#464)

Removed:
- `addSearchProvider()` because it is deprecated (#441)

Changed:
- WebCrypto did not work for Safari (#405)
- Added the new API for `getUserMedia()` (#432)
- Change `drawSystemFocusRing()` to `drawFocusIfNeeded()` (#425, #433)


***


## Changes from 6 to 7

Add:
- Add `<script defer>`
- Add `<data>`
- Add Internationalization API
- Add Encoding API
- Add Fetch API
- Add Web Animation API
- Add Media Stream recorder
- Add Directory upload
- Add codecs: Dolby Digital, Dolby Digital Plus
- Add codecs: H.265

Removed:
- Remove Seamless iframes
- Remove scoped style elements

Changed:
- Added the new API for Shadow DOM
- Improve detection of Pointer Events
- Improve detection of Speech Synthesis
- Deprecate `<input type=datetime>`
- Deprecate `<keygen>`