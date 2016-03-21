## Critical Changes ##
These are modifications since the previous release that require changes in your calls to the binding.

### 1.0.0 ###
*  


## Internal Changes ##
These changes should not require modifications to your bindings calls, but represent major internal changes, often correlating to Rosette API functional changes indicated [here](https://developer.rosette.com/features-and-functions#release-notes).
* The 'retrying requests' mechanism has been removed and the function name has been changed to `makeRequest()`.
* GET and POST requests are now composed and made using cURL instead of with `file_get_contents()`.


### 1.0.0 ###
* The `unit`, `contentType`, and `contentBytes` input parameters have been removed. Base64-encoded input should be sent as an input file.
* The `X-RosetteAPI-Request-Id` and `X-RosetteAPI-ProcessedLanguage` values have been added as response headers.
