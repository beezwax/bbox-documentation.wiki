**`bBox_MacNotificationsGetSettings`**
```
parameters:
 none

result:
 string representation of FileMaker's notification settings in macOS

error:
 none
```
***

script step: none

***

Returns the macOS settings related to FileMaker Pro's access to the Notification Center.

An example of the output is below, with the keys corresponding to what's used in the UNNotificationSettings class:

```
Alert Setting: Enabled
Authorization Status: Authorized
Alert Style: Alert
Badge Setting: Enabled
Critical Alert Setting:Enabled
Direct Messages: Not Supported
Lock Screen Authorization: Enabled
Provides App Notification Settings: 0
Scheduled Delivery: Not Supported
Show Previews: When Authenticated
Sound Setting: Enabled
Time Sensitivity: Not Supported
```
