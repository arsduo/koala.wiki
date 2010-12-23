What's coming up next for Koala?  Enquiring minds want to know!

* **Photo/video upload**: Ruby doesn't provide native support for multipart uploads, so we're working on alternatives to support photo and video uploading.  *Update:* we've successfully integrated [[Nick Sieger's multipart-post gem|https://github.com/nicksieger/multipart-post/]] into Koala.  Since Typhoeus doesn't yet support multipart posts, we'll probably use Net::HTTP for all file uploads initially.  (We'll provide Typhoeus support eventually, even if we have to write it ourselves.)
* **Encrypted UIDs**: Facebook has released [[a proposal|http://developers.facebook.com/docs/authentication/canvas/encryption_proposal]] for encypting UIDs for canvas pages.  Now that the technical details are available, we'll be adding support to Koala.
* **Using http for public requests**: when making requests without an access token (that is, is accessing public data), we should use http if possible rather than https for speed.  (We'll still provide the option to use https, if desired.)
* **api-read**: on a similar note, we should support the faster api-read server for read-only REST API requests.

We'll keep you up to date as we work toward our 1.0 release, right now planned for January.  