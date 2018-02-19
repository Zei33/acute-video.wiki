# Functions

## acuteVideo(target, options)

Initiate a video player on the page.

**target** should reference a single element on the page, generally an empty div.

**options** is a JSON object that contains any customisation options. If an option is left undefined, a default value will be used.

- width (string) : Set the width of the video element. A string representing a CSS value (default "640px").
- height (string) : Set the height of the video element. A string representing a CSS value (default "360px").
- autoplay (boolean) : Whether the video will play as soon as it is ready (default false).
- controlFadeTime (integer) : Time in milliseconds until the controls fade (default 2000).
- title (string) : Set a title for the video (default "").
- subtitle (string) : Set a subtitle for the video (default "").
- playheadColor (string) : Set the playhead progress colour. A string representing a CSS value (default "#f90").
- barBlur (boolean) : Experimental backdrop-filter CSS backing for control bar (default false).
- controlColor (string) : Set control button colours. A string representing a CSS value (default "rgba(255,255,255,0.7)").

Many more options are planned and will be implemented soon.

## acuteSource(target, source)

Add a source video URL to an acute video element.

**target** should reference an already instantiated acute video element.

**source** a string containing a URL for the video file.

Multiple source strings are planned but not yet implemented.