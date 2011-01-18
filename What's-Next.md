What's coming up next for Koala?  Inquiring minds want to know!

* **Photo/video upload**: Ruby doesn't provide native support for multipart uploads, so we're working on alternatives to support photo and video uploading.  *Update:* we've successfully integrated [[Nick Sieger's multipart-post gem|https://github.com/nicksieger/multipart-post/]] into Koala.  Since Typhoeus doesn't yet support multipart posts, we'll probably use Net::HTTP for all file uploads initially.  (We'll provide Typhoeus support eventually, even if we have to write it ourselves.)
* **Encrypted UIDs ([[done|https://github.com/arsduo/koala/commit/7e1a611ffaf45f2dcadb8463c419e2f6405dde1a]]!)**: Facebook has released [[a proposal|http://developers.facebook.com/docs/authentication/canvas/encryption_proposal]] for encypting UIDs for canvas pages.  Now that the technical details are available, we'll be adding support to Koala.
* **Using http for public requests ([[done|https://github.com/arsduo/koala/commit/6a51d6090b3d4592064c2e66c16e5d44be952be3]]!)**: when making requests without an access token (that is, is accessing public data), we will use http instead of https to improve speed.  (This can be overridden either globally or per request, if desired.)
* **api-read ([[done|https://github.com/arsduo/koala/commit/bb20d98d1255069f472d3edde86deadb18afa65f]]!)**: on a similar note, we should support the faster api-read server for read-only REST API requests.

Smaller changes:

* Smarter tests: if your OAuth token for live tests doesn't have the right permissions, you'll now get a notification at the beginning rather than test failures down the line.
* delete_like: a convenience method to remove likes (thanks, Waseem!) 

We'll keep you up to date as we work toward our 1.0 release, right now planned for January.  