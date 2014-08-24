# v0.1.4
* Added feature to consume a pressed surface button. This allows to prevent the button UP event.
* Added CursorClipProxy.clearRow

# v0.1.3
* New class CursorClipProxy
* Code cleanup

# v0.1.2
* TrackBankProxy, MasterTrackProxy
    * Re-enabled VU Observers.

# v0.1.1
Fully API compatible to last version
* AbstractControlSurface
    * Added new getDisplay function. Use instead of direct accessing display.
    * Improvement for handling note off messages
    * Increased display refresh rate from 5 to 70 ms to prevent event queue pollution
* AbstractDisplay
    * Added functions
* TransportProxy
    * Added state of loop button
* Utilities
    * BugFix: changeValue() - knob acceleration faster acceleration when turning to the right than to the left
* ClassLoader
    * Added - FRAMEWORK_4_BITWIG_VERSION constant.

# v0.1.0
* Initial Port from Push4Bitwig