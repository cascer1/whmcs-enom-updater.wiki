While we try to test everything before we release an update, it's possible that the module doesn't do what you'd like it to. Before submitting a new bug report, please check the module log for errors that you might be able to resolve yourself.

## Enabling module logging
By default, WHMCS does not have module logging enabled. to enable this feature, follow these steps:

1. First ensure your Administrator Role has View Module Debug Log permission
2. Then navigate to Utilities > Logs > Module Log
3. Click Enable Debug Logging
4. Now reproduce the issue

## Checking module logs
After reproducing this issue, check the logs to see if there are any errors. Where possible, the module will log the eNom API response, together with the request variables and parsed output. The eNom API response might include details on how to resolve the issue, such as an incorrect API key or unknown domain extension. 

## Enabling debug mode
If you don't see anything useful in the regular module logs, you can try enabling debug mode. This setting can be enabled in the addon settings by navigating to Setup > Addon modules and checking the box.

After enabling debug mode, reproduce the issue again and check the module logs page. The module will have written extra debug logs that may help you identify and resolve the issue.

## Still no luck
If you were unable to resolve the issue using this guide, please [submit an issue](https://github.com/ducohosting/whmcs-enom-updater/issues/new) to let us know.