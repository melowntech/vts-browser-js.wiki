# VTS Browser Autopilot API
This module provides methods for transition between positions.

## Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| flyTo(<[Position](VTS-Browser-Map-API/#position)> position, [FlyOptions](#fly-options)) | this  | Sets map position |
| flyTrajectory(&lt;Array of [Positions](VTS-Browser-Map-API/#position)&gt; trajectory, &lt;Number&gt; samplePeriod) | this | Fly along the provided trajectory |
| cancelFlight() | this  | Cancels the currently executing flight |
| setAutorotate(&lt;Number&gt; speed) | this  | Sets how fast will the map rotate around the observed point. Speed is given in degrees per second. If speed is zero, no rotation is applied. |
| getAutorotate() | Number  | Returns rotation speed in degrees per second. |

## Fly Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| mode | String | "direct" | Sets fly mode. Supported modes are: "direct", "ballistic". |
| maxDuration | Number | 10000 | Sets maximum duration of flight in milliseconds |
| maxHeight | Number | 100000 | Sets maximum height of flight. This option is supported only in "ballistic" mode. |
| samplePeriod | Number | 10 | Sample period in milliseconds. Sets the density of samples of the generated trajectory.  |
| height | Number | null | Sets the height of flight. The height is determined automatically, but can be overridden by this option. This option is supported only in "ballistic" mode. |

## Fly Events
| Event | Data content | Description |
| -------- | -------- | -------- |
| fly-start | <[Position](VTS-Browser-Map-API/#position)> startPosition, <[Position](VTS-Browser-Map-API/#position)> endPosition, <[FlyOptions](#fly-options)> options | When the flight starts. |
| fly-progress | <[Position](VTS-Browser-Map-API/#position)> position, &lt;Number&gt; progress | During the flight. The progress is in percents. |
| fly-end | <[Position](VTS-Browser-Map-API/#position)> position | When the flight ends. |
| autorotate-changed | &lt;Number&gt; speed, &lt;Number&gt; lastSpeed | When autorotation speed is changed. |

