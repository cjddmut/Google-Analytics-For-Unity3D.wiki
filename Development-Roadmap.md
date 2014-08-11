#UAUnity v0.2.0 Features Plan#

Crossed out items means this feature has been implemented and is now available in the [develop branch](https://github.com/cjddmut/Google-Universal-Analytics-For-Unity3D/tree/develop).

* ~~Add support for screen views.~~
* ~~Add support for user IDs.~~
* Add support for sessions.
* Add more options for custom dimensions and metrics. Allow them to be used for more than just hit types.
* Add queuing for reattempting sending events if internet connectivity is dropped.


#Future Feature Ideas#

* Add generic ga() interface to allow advance users to send any command they want.
* Offline caching so unsent event persist through game sessions.
* Full protocol support (commerce, social, ect...).
* API for auto gathering common platform information.
* Correct header information in post data to appropriately identify platform.
* MonoBehaviour components that can be dropped for common analytics (game session play length, game object life length, ect...).
