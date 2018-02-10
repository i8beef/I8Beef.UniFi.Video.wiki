APIs available through the NVR are limited for motion detection. These are my findings on testing various approaches. There doesn't seem to be a legitimate API that provides the right information, so these are the different ways I've found that *could* be used to get an indication of motion being detected.

#### /api/2.0/motion

Provides motion events for the Timeline feature of the NVR application. Because of the intended usage (timeline of recordings) these do not seem to actually be queryable until after a recording has ended. As such, it is only really viable for providing motion timeline information post-event.

These provide a sensitivity rating, so unlike recordings, it seems all motion events make it in eventually, including ones that didn't meet the sensitivity requirement to trigger a recording, but the lack of real time results kills this as a mechanism.

#### /api/2.0/recording

Provides a queryable interface for recordings stored on the NVR. Each recording has a "InProgress" flag to indicate if the recording is still going. This can thus indicate that a motion event has triggered the recording to start, and you don't have to wait for the recording to finish before you can see it is taking place (like motion events).

InProgress value for "always record" cameras hasn't been tested yet, but recordings can be filtered to just motion events, so even if its an issue, one could look for just these triggered recordings...

Notice that this only returns if a recording actually takes place. If the sensitivity level doesn't trigger a recording, you'll never have a chance to grab a notification.

#### WebSockets

The API has a web socket endpoint exposed that carries some real-time data on it in a binary format. A working websocket connection implementation was tried to see what could be grabbed from this stream, but in the end I could not figure out exactly how to get anything meaningful out of it.

There might actually be something to get here, as this is seemingly the mechanism that the "test zone" functionality of the app uses to get the image overlays for that. There is even a small graph in the bottom right hand corner that shows detected motion vs sensitivity cutoff, so this must carry information like that in some way.

Earmarked for further exploration.