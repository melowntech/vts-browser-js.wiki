# Melown API

The Melown API provides a platform for interactive rendering of 3D maps. 

Using this API you can easily embed 3D maps into your website with functionality that can be tailored to your needs.

## MapBrowser

### Usage Example
```html
<script type="text/javascript"
 src="https://cdn.melown.com/libs/melownjs/browser/stable/melown-browser.min.js"></script>
```
```javascript
var map = Melown.mapBrowser('map-div', {
    position: ["obj",14.824728,50.291323,"float",0,-17,-67,0.00,219,90],
    map: "https://cdn.melown.com/mario/store/melown2015/map-config/melown/Bentky-nad-Jizerou/mapConfig.json"
});
```
More examples can be found [here](#more-examples).

### Creation 
| Factory | Description |
| -------- | -------- |
| Melown.mapBrowser( &lt;HTMLElement/String&gt; id, <[BrowserOptions](#mapbrowser-state-options)> options? )   | Creates the map browser in the provided HTML element. Initial state of the browser can be set by options. |

### Options 
#### Map State Options

| Option | Type | Default | Runtime | Description |
| -------- | -------- | -------- | -------- | -------- |
| position | [Position](#definition-of-position) | null | true | Sets initial map position. If position is not defined then default map position is used. |
| view | String or [View](#definition-of-view) | null | true | Sets initial map view. If position is not defined then default map view is used.|
| map | URL | null | true | Sets URL to map. |

#### Navigation

| Option | Type | Default | Runtime | Description |
| -------- | -------- | -------- | -------- | -------- |
| panAllowed | Bool | true | true | Whether the map can be panned  |
| rotationAllowed | Bool | true | true | Whether the map can be rotated |
| zoomAlowed | Bool | true | true | Whether the map can be zoomed |
| jumpAlowed | Bool | false | true | Whether the map can be moved to a new position by doubleclick |
| navigationMode | String | "free" | true | Sets navigation mode for maps with lat , lon navigation srs. Posible values are: "free", "azimuthal" |
| minViewExtent | Number | 150 | true | Sets minimal view extent into which the user can zoom in |
| maxViewExtent | Number | MAX_INTEGER | true | Sets maximal view extent into which the user can zoom out |
| sensitivity | Array Numbers | [1, 0.12, 0.05] | true | Sets sensitivity of pan, rotate and zoom user actions |
| inertia | Array Numbers | [0.81, 0.9, 0.7] | true | Sets inertia of pan, rotate and zoom user actions |
| positionInUrl | Bool | false | true | Whether the map position will be present in the URL as a URL parameter |

#### Controls 

| Option | Type | Default | Runtime | Description |
| -------- | -------- | -------- | -------- | -------- |
| controlCompass | Bool | true | true | Sets control visibility |
| controlZoom | Bool | true | true | Sets control visibility |
| controlSpace | Bool | true | true | Sets control visibility |

#### Advanced Options 

| Option | Type | Default | Runtime | Description |
| -------- | -------- | -------- | -------- | -------- |
| mapCache | Number | 900 | false | Sets map resource cache size in MBs |
| mapGPUCache | Number | 360 | false | Sets map GPU cache size in MBs |
| mapMetatileCache | Number | 60 | false | Sets map metatile cache size in MBs |
| mapTexelSizeFit | Number | 1.1 | false | Sets desired size of of map texels  |
| mapTexelSizeTolerance | Number | 2.2 | false | Sets maximum temporal size of of map texels  |
| mapDownloadThreads | Number | 6 | false | Sets how many files can be downloaded concurrently. |
| mapMaxProcessingTime | Number | 2000 | false | Sets how much time can used for processing resources during one frame. [unimplemented] |
| mapMobileMode | Bool | false | false | Forces map to be presented in mobile mode (degraded details). Mobile device is normally detected automatically. |
| mapMobileModeAutodect | Bool | true | false | Set whether mobile device is autodetected.  |
| mapMobileTexelDegradation | Number | 1 | false | Sets how much will the map be degraded in mobile mode. |
| mapNavSamplesPerViewExtent | Number | 4 | false | Navigation samples per view extent. |
| mapLoadMode | String | topdown | false |  Sets how will be map loaded. Possible values are: "topdown", "fit", "fitonly".  The "topdown" mode load map gradually from lower detail to final detail level.  The "fit" mode loads map only in final detail level with some detail tolerance during map navigation. The "fitonly" mode loads map only in final detail level, but without detail tolerance during map navigation. |
| rendererAntialiasing | Bool | true | false | Set whether rendered primitives will be antialiased |
| rendererAllowScreenshots | Bool | false | false | Set whether screenshots of color buffer are allowed |
| rendererAntialiasing | Bool | true | false | Set whether rendered primitives will be antialiased |

## Presentations

See a dedicated page: [Presentations](https://github.com/Melown/melown-api/wiki/Melown-API-Presenter)

## Events
### Creating Event Listener
| Method | Returns | Description |
| -------- | -------- | -------- |
| on(&lt;String&gt; name, &lt;Function&gt; function) | Function | Creates an event listener. Which event is listened to is defined by its name. Once the event occurs the provided function is called. The method returns a function which is a destructor of the created event listener. |

### General Events
| Event | Data content | Description |
| -------- | -------- | -------- |
| tick | null | Core heart beat |

### Map Events
| Event | Data content | Description |
| -------- | -------- | -------- |
| map-loaded | null  | Called once the map is loaded. From that moment map the interface is accessible.  |
| map-unloaded | null  | Called when the map is destroyed. From that moment the map interface is no longer accessible. |
| map-position-changed | <[Position](#definition-of-position)> position | Called when the map position is changed. |
| map-position-panned | null | Called when the map is panned |
| map-position-rotated | null | Called when the map is rotated |
| map-position-zoomed | null | Called when the map is zoomed |
| map-update | null | Called after the map is rendered |

## MapBrowser Methods

### General Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| getRenderer() | &lt;Renderer&gt; | Returns the [Renderer](#renderer) interface |
| getUI() | &lt;UI&gt; | Returns the [UI](#user-interface) interface |
| getProj4() | &lt;UI&gt; | Returns the [Proj4](#proj4) interface |
| loadMap() | this | Loads a map [experimental] |
| destroyMap() | this | Destroys a loaded map [experimental] |
| destroy | this | All core resource are released [experimental] |

### Methods for Modifying Map State

| Method | Returns | Description |
| -------- | -------- | -------- |
| setPosition(<[Position](#definition-of-position)> position) | this  | Sets map position |
| setView(&lt;String/[View](#definition-of-view)&gt; view) | this | Sets map view by ViewID or by [View](#definition-of-view) object |

### Methods for Getting Map State

| Method | Returns | Description |
| -------- | -------- | -------- |
| getPosition | [Position](#definition-of-position)  | Returns the current map position |
| getView | String | Returns the current map view |
| getCurrentCredits | Array of Strings | Returns credits for the currently visible area |

### Methods for Options
Most map options can be set in runtime by the following methods. Whether an option can be changed in runtime is indicated by "Runtime" value in the options table.

| Method | Returns | Description |
| -------- | -------- | -------- |
| setParam(&lt;String&gt; key, &lt;?&gt; value) | this | Sets a map option |
| setParams(<[BrowserOptions](#mapbrowser-state-options)> options) | this | Sets map options |
| getParam(&lt;String&gt; key) | this | Gets a map option value |

### Methods for Layers, Surfaces and Views

| Method | Returns | Description |
| -------- | -------- | -------- |
| getViews | Array of Strings | Returns an array of supported viewIDs |
| getViewInfo(&lt;String&gt; viewID) | [View](#definition-of-view) | Returns view info |
| getBoundLayers | Array of Strings | Returns an array of supported free layers |
| getBoundLayerInfo(&lt;String&gt; layerID) | [BoundLayer](#definition-of-boundlayer) | Returns bound layer info |
| getFreeLayers | Array of Strings | Returns an array of supported free layers |
| getFreeLayerInfo (&lt;String&gt; layerID) | [FreeLayer](#definition-of-freelayer) | Returns free layer info |
| getSurfaces | Array of Strings | Returns an array of supported surfaces |
| getSurfaceInfo(&lt;String&gt; surfaceID) | [Surface](#definition-of-surface) | Returns surface info |
| getReferenceFrame() | [ReferenceFrame](#definition-of-referenceframe) | Returns an object with reference frame information |
| getSrses | Array of Strings | Returns an array of map SRSs |
| getSrsInfo(&lt;String&gt; srsID) | [Srs](#definition-of-srs) | Returns SRS info |
| getCredits | Array of Strings | Returns an array of map credits |
| getCurrentCredits | Array of Strings | Returns credits for the currently visible area |
| getCreditInfo(&lt;String&gt; creditID) | [Credit](#definition-of-credit) | Returns credit info |

### Methods for Conversions
| Method | Returns | Description |
| -------- | -------- | -------- |
| convertPositionViewMode(<[Position](#definition-of-position)> position, &lt;String&gt; mode) | [Position](#definition-of-position) | Returns the position in the desired view mode. Supported modes are: "obj","subj" |
| convertPositionHeightMode(<[Position](#definition-of-position)> position, &lt;String&gt; heightMode) | [Position](#definition-of-position) | Returns the position in the desired height mode. Supported modes are: "fix","float" |
| convertCoords(&lt;String&gt;; sourceSrs, &lt;String&gt;; destinationSrs, &lt;Coords&gt; coords) | [Coords](#definition-of-coords) | Converts coordinates from source SRS to destination SRS. Coordinates have to be in fixed height mode. |
| convertCoordsFromNavToPhys(&lt;Coords&gt; coords, &lt;String&gt; heightMode) | [Coords](#definition-of-coords) | Converts navigation coordinates to physical coordinates. "heightMode" tells in which height mode are the navigation coordinates. Supported height modes are: "fix","float" |
| convertCoordsFromNavToCanvas(&lt;Coords&gt; coords, &lt;String&gt; heightMode) | [Coords](#definition-of-coords) | Converts navigation coordinates to canvas coordinates. Supported height modes are: "fix","float" |
| convertCoordsFromPhysToCanvas(&lt;Coords&gt; coords, &lt;) | [Coords](#definition-of-coords) | Converts physical coordinates to canvas coordinates. |
| convertCoordsFromNavToCameraSpace(&lt;Coords&gt; coords, &lt;String&gt; heightMode) | [Coords](#definition-of-coords) | Converts navigation coordinates to camera coordinates. The camera coordinates are used for matrices in shaders. "heightMode" tells in which height mode are the navigation coordinates. Supported height modes are: "fix","float" |
| convertCoordsFromPhysToCameraSpace(&lt;Coords&gt; coords, &lt;) | [Coords](#definition-of-coords) | Converts physical coordinates to canvas coordinates. The camera coordinates are used for matrices in shaders. |

### Methods for Position
| Method | Returns | Description |
| -------- | -------- | -------- |
| clonePosition(<[Position](#definition-of-position)> position) | [Position](#definition-of-position) | Creates a copy of position. |
| arePositionsSame(<[Position](#definition-of-position)> position, <[Position](#definition-of-position)> position2) | Bool | Returns whether the provided positions are the same. |
| setPositionCoords(<[Position](#definition-of-position)> position, <[Coords](#definition-of-coords)> coords) | [Position](#definition-of-position) | Sets position coordinates. |
| getPositionCoords(<[Position](#definition-of-position)> position) | [Coords](#definition-of-coords) | Returns position coordinates. |
| setPositionHeight(<[Position](#definition-of-position)> position, &lt;Number&gt; height) | [Position](#definition-of-position) | Sets position height. |
| getPositionHeight(<[Position](#definition-of-position)> position) | Number | Returns position height. |
| setPositionOrientation(<[Position](#definition-of-position)> position, <[Orietation](#definition-of-orientation)> orientation) | [Position](#definition-of-position) | Sets position orientation. |
| getPositionOrientation(<[Position](#definition-of-position)> position) | [Orietation](#definition-of-orientation) | Returns position orientation. |
| setPositionViewExtent(<[Position](#definition-of-position)> position, &lt;Number&gt; extent) | [Position](#definition-of-position) | Returns position view extent. |
| getPositionViewExtent(<[Position](#definition-of-position)> position) | Number | Returns position view extent. |
| setPositionFov(<[Position](#definition-of-position)> position, &lt;Number&gt; fov) | [Position](#definition-of-position) | Sets position FOV. |
| getPositionFov(<[Position](#definition-of-position)> position) | Number | Returns position FOV. |
| getPositionViewMode(<[Position](#definition-of-position)> position) | String | Returns position view mode. Possible values are: "obj", "subj" |
| getPositionHeightMode(<[Position](#definition-of-position)> position) | String | Returns position height mode. Possible values are: "fix", "float" |
| movePositionCoordsTo(<[Position](#definition-of-position)> position, &lt;Number&gt; azimuth, &lt;Number&gt; distance) | [Position](#definition-of-position) | Moves position coordinates by provided azimuth and distance. |
| getCanvasCoords(<[Position](#definition-of-position)> position) | [Coords](#definition-of-coords) | Returns canvas coordinates of provided position. |
| getCameraCoords(<[Position](#definition-of-position)> position, &lt;String&gt; heightMode) | [Coords](#definition-of-coords) | Returns canvas coordinates of provided position. Possible values for height mode are: "fix", "float" |

### Method for Measuring
| Method | Returns | Description |
| -------- | -------- | -------- |
| getSurfaceHeight(<[Coords](#definition-of-coords)> coords, &lt;Number&gt; precision) | [Number height, Bool precisionReached, Bool heightNotAccesible ] | Returns surface height at given coordinates. If the height reached desired precision then "precisionReached" element value is true. If "precisionReached" element value is false it means the needed data is not loaded yet. You need to keep calling this function at the desired coordinates until "precisionReached" is true. It may happen that height information for the given coordinates is not present at all. In that case the element "heightNotAccesible" is false. |
| getDistance(<[Coords](#definition-of-coords)> coords, <[Coords](#definition-of-coords)> coords2, &lt;Bool&gt; includingHeight) | [Number distance, Number azimuth] | Returns the shortest distance between the coordinates, and the azimuth from the first coordinate to the second coordinate. The parameter "includingHeight" sets whether coordinates heights will be taken into account for distance computation. |
| getHitCoords(&lt;Number&gt; screenX, &lt;Number&gt; screenY, &lt;String&gt; heightMode) | [Coords](#definition-of-coords) | Returns navigation coordinates of the surface point lying underneath the screen point defined by the screen coordinates. Possible values for height mode are: "fix", "float". If no surface is present under the provided screen coordinates, null value is returned. |
|isPointInsideCameraFrustum(&lt;Coords&gt; coords)|Bool| Returns whether the point is visible in the camera frustum. The point is located by physical coordinates. |
|isBBoxInsideCameraFrustum(&lt;Array of Coords&gt;  bbox)|Bool| Returns whether the axis aligned bounding box is visible in the camera frustum. BBox is defined by two physical coordinates. First coordinates represents BBox corner with minimal values and second represents corner with maximal values. |

### Methods for Accessing GPU Map Cache

| Method | Returns | Description |
| -------- | -------- | -------- |
| getGpuCache() | GpuCache | Returns an interface to the GPU cache |

#### GPUCache Methods for working with Cache Items

| Method | Returns | Description |
| -------- | -------- | -------- |
| addItem(&lt;Number&gt; size, &lt;Function&gt; destructor) | CacheItem | Creates an item in the GPU cache. If the cache does not have enough space, 'destructor' is called. |
| removeItem(&lt;CacheItem&gt; item) | CacheItem | Removes 'item' from the GPU cache |
| itemUsed(&lt;CacheItem&gt; item) | CacheItem | Puts 'item' on top of the cache |

### Methods for generating trajectories
| Method | Returns | Description |
| -------- | -------- | -------- |
| generateTrajectory(<[Position](#definition-of-position)> sourcePosition, <[Position](#definition-of-position)> destinationPosition, &lt;TrajectoryOptions&gt; options) | Array of [Positions](#definition-of-position) | Generates a trajectory from source position to destination position. Returns the trajectory as an array of Positions. |

#### Trajectory Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| type | String | "auto" | Sets trajectory type. Supported types are: "auto", "direct", "ballistic", "pih [unsupported]" |
| maxHeight | Number | 100000 | Sets maximum trajectory height. This option is supported only in "ballistic" mode. |
| maxDuration | Number | 10000 | Sets maximum duration of flight in milliseconds.  |
| samplePeriod | Number | 10 | The sample period in milliseconds. Sets density of samples of the generated trajectory.  |
| height | Number | null | Sets height of flight. The height is determined automatically, but can be overridden by this option. This option is supported only in "ballistic" mode. |

### Camera Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| getCameraInfo() | [CameraInfo](#content-of-camera-info) | Returns information about the currently used camera. |

#### Content of Camera Info
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| projection-matrix | [Matrix](#definition-of-matrix) | -- | Projection matrix |
| view-matrix | [Matrix](#definition-of-matrix) | -- | View matrix |
| view-projection-matrix | [Matrix](#definition-of-matrix) | -- | View-Projection matrix |
| position | [Coords](#definition-of-coords) | -- | Position of the camera in Physical Space |
| vector | [Coords](#definition-of-coords) | -- | Look vector of the camera in Physical Space |

### Render Slots Methods
The following methods allow working with render slots. By default, the map contains only one render slot with id "map" which renders the map. It is possible to add additional slots. These slots can render additional features over the rendered map using core rendering functions. Rendering slots form a stack. This stack is processed in sequential order. 

| Method | Returns | Description |
| -------- | -------- | -------- |
| addRenderSlot(&lt;String&gt; id, &lt;Function&gt; callback, &lt;Bool&gt; enabled) | this | Adds a render slot with provided id. Once the slot is about to be processed the callback is called. The callback is a one parameter function(renderChannel). The render channel specifies the purpose of rendering. Possible values are "base" or "hit". The "base" value means rendering to the user screen. The "hit" value means rendering to a texture with a special shader. The resulting hit texture is used by the method getHitCoords. |
| moveRenderSlotBefore(&lt;String&gt; whichId, &lt;String&gt; whereId) | this | Moves rendering slot identified by "whichId" before another slot identified by "whereId" |
| moveRenderSlotAfter(&lt;String&gt; whichId, &lt;String&gt; whereId) | this | Moves rendering slot identified by "whichId" after another slot identified by "whereId" |
| removeRenderSlot(&lt;String&gt; id) | this | Removes a rendering slot |
| setRenderSlotEnabled(&lt;String&gt; id, &lt;Bool&gt; state) | this | Enables or disables a rendering slot. |
| getRenderSlotEnabled(&lt;String&gt; id) | Bool | Returns the enable state of a rendering slot. |

### Autopilot Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| flyTo(<[Position](#definition-of-position)> position, [FlyOptions](#fly-options)) | this  | Sets map position |
| flyTrajectory(&lt;Array of [Positions](#definition-of-position)&gt; trajectory, &lt;Number&gt; samplePeriod) | this | Fly along the provided trajectory |
| cancelFlight() | this  | Cancels the currently executing flight |
| setAutorotate(&lt;Number&gt; speed) | this  | Sets how fast will the map rotate around the observed point. Speed is given in degrees per second. If speed is zero, no rotation is applied. |
| getAutorotate() | Number  | Returns rotation speed in degrees per second. |

### Fly Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| mode | String | "direct" | Sets fly mode. Supported modes are: "direct", "ballistic". |
| maxDuration | Number | 10000 | Sets maximum duration of flight in milliseconds |
| maxHeight | Number | 100000 | Sets maximum height of flight. This option is supported only in "ballistic" mode. |
| samplePeriod | Number | 10 | Sample period in milliseconds. Sets the density of samples of the generated trajectory.  |
| height | Number | null | Sets the height of flight. The height is determined automatically, but can be overridden by this option. This option is supported only in "ballistic" mode. |

### Fly Events
| Event | Data content | Description |
| -------- | -------- | -------- |
| fly-start | <[Position](#definition-of-position)> startPosition, <[Position](#definition-of-position)> endPosition, <[FlyOptions](#fly-options)> options | When the flight starts. |
| fly-progress | <[Position](#definition-of-position)> position, &lt;Number&gt; progress | During the flight. The progress is in percents. |
| fly-end | <[Position](#definition-of-position)> position | When the flight ends. |
| autorotate-changed | &lt;Number&gt; speed, &lt;Number&gt; lastSpeed | When autorotation speed is changed. |

### Remaining Map Related Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| redraw() | null | Forces the map to redraw. |
| setLoaderSuspended(&lt;Bool&gt; state) | this | Temporarily stops map loader activity or enables it again. |
| getLoaderSuspended() | Bool | Returns the map loader suspend status. |

## Renderer

### Renderer State Methods

| Method | Returns | Description |
| -------- | -------- | -------- |
| clear(<[ClearOptions](#clear-options)> options) | this | Clears the renderer. |
| createState(<[StateOptions](#create-state-options)> options) | RenderState | Creates a renderer state. |
| setState(<[RenderState](#render-state)> state) | this | Sets a renderer state. |

#### Clear Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| clearColor | bool | true | Sets whether the screen color buffer will be cleared. |
| clearDepth | bool | true | Sets whether the screen depth buffer will be cleared. |
| color | RGBA | [255,255,255,255] | Sets the color to which the color buffer will be cleared. |
| depth | Number | 1.0 | Sets he depth to which the depth buffer will be cleared.  |

#### State Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| blend | bool | false | Sets whether the rendered primitives will be blended. Read more about the blending operation below. |
| stencil | bool | false | Sets whether the rendered primitives will write and test the stencil buffer. Read more about the stencil operation below. |
| zoffset | Number | 0 | Sets whether the rendered primitives will be have a depth offset. |
| zwrite | bool | true | Sets whether the rendered primitives will write to the depth buffer.  |
| ztest | bool | true | Sets whether the rendered primitives will test the depth buffer.  |
| zequal | bool | true | Sets the depth buffer test. If true the test is "less or equal". If false the test is "less only".  |
| culling | bool | true | Sets whether the rendered polygons will be face culled. |

Todo: definition of blend and stencil operation.

### Resource Creation Methods

| Method | Returns | Description |
| -------- | -------- | -------- |
| createTexture(<[CreateTextureOptions](#create-texture-options)> options) | GpuTexture | Creates a texture. |
| createMesh(<[CreateMeshOptions](#create-mesh-options)> options) | GpuMesh | Creates a mesh. |
| createShader(<[CreateShaderOptions](#create-shader-options)> options) | GpuShader | Creates a shader. |

#### Create Texture Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| source | Image/Uint8Array | null | Sets data source from which the texture will be created |
| width | Number | null | Width of the texture. Used only when the texture is generated from a Uint8Array |
| height | Number | null | Width of the texture. Used only when the texture is generated from a Uint8Array |
| filter | String | "linear" | Texture filtering used for rendering. Posible values are: "nearest", "linear", "trilinear". |
| repeat | Bool | false | Set whether the texture will be repeated. |

#### Create Mesh Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| vertices | Float32Array | null | Sets polygon vertices. |
| vertex-size | Number | 3 | Sets size of the vertex vector. |
| uvs | Float32Array | null | Sets polygon uv vertices. |
| uv-size | Number | 2 | Sets the size of the uv vector. |

#### Create Shader Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| vertex-shader | string | null | Sets vertex shader code. |
| fragment-shader | string | null | Sets fragment shader code. |

### Resource Removal Methods

| Method | Returns | Description |
| -------- | -------- | -------- |
| removeResource(object resource) | null | Destroys resources. Resource data will be removed from memory. Supported resources are: Texture, Mesh, Shader. |

### Render Jobs Methods

| Method | Returns | Description |
| -------- | -------- | -------- |
| addJob(<[AddJobOptions](#add-job-options)> options) | this | Adds a render job. |
| clearJobs() | this | Clears render jobs. |

#### Add Job Options
TODO: 

### Rendering Methods

| Method | Returns | Description |
| -------- | -------- | -------- |
| drawMesh(<[DrawMeshOptions](#draw-mesh-options)> options) | this | Draws a Mesh. |
| drawImage(<[DrawImageOptions](#draw-mesh-options)> options) | this | Draws a 2D Image in screen space. |
| drawBillboard(<[DrawBillboardOptions](#draw-mesh-options)> options) | this | Draws a 3D Billboard. |
| drawLinestring(<[DrawLinestringOptions](#draw-mesh-options)> options) | this | Draws a Linestring in screen space. |
| drawJobs(<[DrawJobsOptions](#draw-jobs-options)> options) | this | Draws Jobs. |

#### Draw Mesh Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| mesh | GPUMesh | null | Sets a mesh to be rendered. |
| texture | GPUTexture | null | Sets a texture. |
| shader | GPUShader/String | "textured" | Sets a shader. There is a set of named built in shaders. Supported built in shaders are: "textured", "shaded", "textured-and-shaded", "hit". |
| shader-attributes | Object | null | All object properties and values will be applied to the shader as attributes. The attributes have the following form: "attribute" : "nameInShader". Supported attributes are "vertex", "uv", "normal". |
| shader-variables | Object | null | All object properties and values will be applied to the shader as variables. The variables have the following form: "name" : ["variableType", value]. Supported variable types are: "floatArray", "float", "mat4", "vec2", "vec3", "vec4", "sampler". |

#### Draw Mesh Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| mesh | GPUMesh | null | Sets a mesh to be rendered. |
| texture | GPUTexture | null | Sets a texture. |
| shader | GPUShader/String | "textured" | Sets a shader. There is a set of named built in shaders. Supported built in shaders are: "textured", "shaded", "textured-and-shaded", "hit". |
| shader-attributes | Object | null | All object properties and values will be applied to the shader as attributes. The attributes have the following form: "attribute" : "nameInShader". Supported attributes are "vertex", "uv", "normal". |
| shader-variables | Object | null | All object properties and values will be applied to the shader as variables. The variables have the following form: "name" : ["variableType", value]. Supported variable types are: "floatArray", "float", "mat4", "vec2", "vec3", "vec4", "sampler". |

#### Build in Shaders
| name | Description |
| -------- | -------- |
| textured | Textured mesh without lighting. Supported variables are: "uMV" - model view matrix(mat4). |
| shaded | Untextured mesh with lighting only.  |
| textured-and-shaded | Textured mesh with lighting. |
| hit | Special shader used for meshes which can be detected by the getHitCoords method. |

Supported variables for build in shaders are:

| name | type | Description |
| -------- | -------- | -------- |
| uMV | mat4 | The model view matrix. |
| uProj | mat4 | The projection matrix. |
| uFogDensity | float | The fog factor. Zero value means no fog. |
| uMaterial | mat4 | The matrix defining material with the following form. [aR, aG, aB, 0, dR, dG, dB, 0, sR, sG, sB, 0, shininess, 0, 0, 0]. Where aR, aG, aB is ambient color, dR, dG, dB is diffuse color, sR, sG, sB is specular color. Range of values is from 0 to 255. |

#### Draw Image Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| rect | Rect | null | Sets image area. Rect is defined as [left, top, width, height] in screen pixels. |
| texture | GPUTexture | null | Sets the texture. |
| texrure-rect | Rect | null |  [unimplemented] Sets texture area. Rect is defined as [left, top, width, height] in texture pixels. If this option is not defined the whole texture area will be rendered. |
| depth | Number | 0 | Sets depth position of the image. |
| depth-test | false | null | Sets whether the depth buffer will be tested. |
| write-depth | Bool | false | Sets whether depth will be written to the depth buffer. |
| blend | Bool | false | Sets whether the billboard will be blended with background. |
| use-state | Bool | false | Sets whether the current state will be used for rendering. If state is used then options like "depth-test",  "write-depth", "blend" will be determined by the render state itself. Use of render state can speed up rendering of primitives which share the same render state. |

#### Draw Billboard Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| mvp | [Matrix](#definition-of-matrix) | null | Sets the Model-View-Projection matrix. |
| texture | GPUTexture | null | Sets the texture. |
| texrure-rect | Rect | null |  [unsupported] Sets texture area. Rect is defined as [left, top, width, height] in texture pixels. If this option is not defined the whole texture area will be rendered. |
| depth-test | false | null | Sets whether the depth buffer will be tested. |
| write-depth | Bool | false | Sets whether the depth will be written to the depth buffer. |
| blend | Bool | false | Sets whether the billboard will be blended with background. |
| use-state | Bool | false | Sets whether the current state will be used for rendering. If state is used then options like "depth-test",  "write-depth", "blend" will be determined by the render state itself. Use of render state can speed up rendering of primitives which share same render state. |

#### Draw Line String Options
| Option | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| points | Array of Point2D | null | Array of line points where point is defined as [left, top]. |
| color | RGBA | [255,255,255,255] | Color of the line. |
| size | Number | null | Width of the line in pixels. |
| depth-test | false | null | Sets whether the depth buffer will be tested |
| write-depth | Bool | false | Sets whether the depth will be written to the depth buffer. |
| blend | Bool | false | Sets whether the line will be blended with background. |
| use-state | Bool | false | Sets whether the current state will be used for rendering. If state is used then options like "depth-test",  "write-depth", "blend" will be determined by the render state itself. Use of render state can speed up rendering of primitives which share same render state. |

#### Canvas Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| getCanvasCoords(<[Coords](#definition-of-coords)> coords, <[Matrix](#definition-of-matrix)> mvp) | [Coords](#definition-of-coords) | Returns the position of a 3D point in screen coordinates (pixels). Position of the 3D point has to be relative to the camera.  |
| getCanvasSize() | [width, height] | Returns the size of the screen in pixels. |

## User Interface

### General Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| getControl(&lt;String&gt; id) | [Control](#control-methods) | Get UI control. The map browser has these built in controls: "compass", "scale", "zoom", "layers" |
| addControl(&lt;String&gt; id, &lt;String&gt; html, &lt;Bool&gt; visible) | [Control](#control-methods) | Creates a new UI control. Content of the control is defined by an HTML string. |
| removeControl(&lt;String&gt; id) | null | Removes a UI control. |
| getMapElement() | [Element](#element-methods) | Returns the element used for displaying the map. This element is usable for listening for events (mouse, touch, ...). |

### Control Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| setVisible(&lt;Bool&gt; state) | [Control](#control-methods) | Set UI control visibility state. |
| getVisible() | Bool | Get UI control visibility state. |
| setHtml(&lt;String&gt; id, &lt;String&gt; html) | [Control](#control-methods) | Sets HTML content of the UI control. |
| getElement(&lt;String&gt; id) | [Element](#element-methods) | Get UI control element by HTML element id. |

### Element Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| setStyle(&lt;String&gt; key, &lt;String&gt; value) | [Element](#element-methods) | Sets element style. |
| getStyle(&lt;String&gt; key) | String | Returns element style. |
| setClass(&lt;String&gt; name) | [Element](#element-methods) | Sets element class. |
| getClass() | String | Returns element class. |
| hasClass(&lt;String&gt; name) | Bool | Returns whether element has class. |
| addClass(&lt;String&gt; name) | [Element](#element-methods) | Adds a class to element classes. |
| removeClass(&lt;String&gt; name) | [Element](#element-methods) | Removes a class from element classes. |
| on(&lt;String&gt; eventName, &lt;Function&gt; callback) | [Element](#element-methods) | Adds an event listener to the element. The event names are the same as DOM event names. Callback is called with [Event](event-methods) object as a parameter. Additional event names "drag", "dragstart", "dragend" can be used when dragging events are enabled by setDraggableState.  |
| once(&lt;String&gt; eventName, &lt;Function&gt; callback) | [Element](#element-methods) | Adds an event listener to the element. This event listener is automatically removed when the callback occurs.  |
| off(&lt;String&gt; eventName, &lt;Function&gt; callbak) | [Element](#element-methods) | Removes an event listener from the element.  |
| fire(&lt;String&gt; eventName, &lt;Object&gt; data) | [Element](#element-methods) | Calls an event listener with custom event data.  |
| setDraggableState(&lt;Bool&gt; state) | [Element](#element-methods) | Sets whether dragging events are enabled. Dragging events are: "drag", "dragstart", "dragend". |
| getDraggableState() | Bool | Returns whether dragging events are enabled. |
| getDraggingState() | DraggingState | Returns the state of dragging. |

### Event Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| getMouseButton() | String | Returns the name of mouse button used. Possible values are: "left", "right", "middle". This event method is supported for the following events: "mousedown", "mouseup". |
| getMouseCoords() | Array | Returns coordinates of the mouse cursor [X,Y]. This event method is supported for the following events: "mousedown", "mouseup", "mousemove", "dragstart", "dragend", "drag". |
| getDragDelta() | Array | Returns drag delta [DX,DY]. This event method is supported for the "drag" event. |
| getDragButton(&lt;String&gt; button) | Bool | Returns whether the mouse button is pressed. Possible button names are: "left", "right", "middle". This event method is supported for the following events: "dragstart", "dragend", "drag". |
| getWheelDelta() | Number | Returns wheel delta. This event method is supported for the "mousewheel" event. |
| getTouchesCount() | Number | Returns the number of interacting touches. This event method is supported for the following events: "touchstart", "touchend", "touchmove". |
| getTouchCoords(&lt;Number&gt; index) | Array | Returns the coordinates of the touch point [X,Y]. This event method is supported for the following events: "touchstart", "touchend", "touchmove". |

## Proj4
Usage of the Proj4.js library is documented at this [page](http://proj4js.org/).

## Math
A set of static functions which make work with matrices and vectors a little bit easier. 
*  mat4 is a 4x4 row major matrix (array of 16 numbers)
*  mat3 is a 3x3 row major matrix (array of 9 numbers)
*  vec3 is an array of 3 numbers [x,y,z]

| Method | Returns | Description |
| -------- | -------- | -------- |
| mat4Multiply(a,b,c) | mat4 | Multiplies matrices "a" and "b" and stores the result into the matrix "c". If matrix "c" is not provided the result is stored into matrix "a". |
| mat4Inverse(a,b) | mat4 | Inverts matrix "a"and stores the result into matrix "b". If matrix "b" is not provided the result is stored into matrix "a". |
| mat4ToMat3(a,b) | mat3 | Copies the 3x3 submatrix of the 4x4 matrix "a"and stores it into matrix "b". |
| mat4ToInverseMat3(a,b) | mat3 | Copies the 3x3 submatrix of the 4x4 matrix "a"and stores it inverted in matrix "b". |
| mat4Transpose(a,b) | mat4 | Transposes matrix "a" and stores the result in matrix "b". If matrix "b" is not provided the result is stored in matrix "a". |
| mat3Transpose(a,b) | mat3 | Transposes matrix "a" and stores the result in matrix "b". If matrix "b" is not provided the result is stored in matrix "a". |
| vec3Normalize(a,b) | vec3 | Normalizes vector "a"and stores the result in vector "b". If vector "b" is not provided the result is stored in vector "a". |
| vec3Dot(a,b) | Number | Returns the dot product of vectors "a"and "b". |
| vec3Cross(a,b,c) | Number | Takes the cross product of vectors "a" and "b" and stores the result in vector "c". If vector "c" is not provided the result is stored in vector "a". |
| vec3Length(a) | Number | Returns the Euclidean length of the vector. |

## Utility
A set of static helper functions. 

| Method | Returns | Description |
| -------- | -------- | -------- |
| Melown.Http.imageFactory(&lt;String&gt; URL, &lt;Function&gt; onLoaded, &lt;Function&gt; onError) | Image | Creates a DOM image object from the provided URL which points to the image resource. Once the image is loaded the onLoaded function is called. If some error occurs the onError function is called.  |
| Melown.Http.loadJSON(&lt;String&gt; URL, &lt;Function&gt; onLoaded, &lt;Function&gt; onError) | null | Loads a JSON from the provided URL. Once the JSON is loaded the onLoaded(data) function is called. The first argument of this function is a data object with the file content. If an error occurs the onError function is called.  |
| Melown.Http.loadBinary(&lt;String&gt; URL, &lt;Function&gt; onLoaded, &lt;Function&gt; onError) | null | Loads a binary file from the provided URL. Once the file is loaded the onLoaded(data) function is called. The first argument of this function is an array buffer object with the file content. If an error occurs the onError function is called.  |

## Definition of MapBrowser objects

### Definition of Position

The position is defined as an array of the following values:

| Index | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| 0 | String | "obj" | Type of view mode. Possible modes are: "obj", "subj".  |
| 1 | Number | 0 | X coordinate in navigation SRS. |
| 2 | Number | 0 | Y coordinate in navigation SRS  |
| 3 | String | "float" | Type of height mode. Possible modes are: "fix", "float".  |
| 4 | Number | 0 | Z coordinate. |
| 5 | Number | 0 | Yaw component of orientation in NED based Euler angles.  |
| 6 | Number | 0 | Pitch component of orientation in NED based Euler angles.  |
| 7 | Number | 0 | Roll component of orientation in NED based Euler angles. |
| 8 | Number | 400 | Vertical extent of camera view, measured at the center of orbit in physical SRS units.  |
| 9 | Number | 90 | Vertical FOV, measured in degrees. |

View Modes:

| Mode | Description |
| -------- | -------- |
| "obj" | XYZ coordinates represent the center of camera orbit. Orientation is measured at the center of orbit.  |
| "subj" | XYZ coordinates represent the center of perspectivity. Orientation is measured at the center of perspectivity.  |

Height Modes:

| Mode | Description |
| -------- | -------- |
| "fix" | Z coordinate is in navigation SRS. |
| "float" | Z coordinate represents AGL (Above Ground Level). |

More information about positions will be provided in VTS Format Documentation.

### Definition of View
The Map View is an object with the following properties:

| Property | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| surfaces | Array of Strings | null | Surfaces used in the map view. Value is an object where property names represent which surfaces are visible. Property values are arrays with names of bound layers that will be used for the particular surface. A bound layer can be defined by a string id or by an object with a string property "id". Additionally, a bound layer defined by an object can contain the "alpha" property. Alpha is a number from zero to one, where zero means full transparency. Default alpha value is one (fully opaque). See examples below. |
| freeLayers | Array of Layers | null | Free layers used in map view Layer can be represented as a string or as an object with additional parameters. |

Example of a view with one surface "town".
```javascript
{
  surface: { "town": [] }
  freeLayers : {}
}
```

Example of a view with two surfaces "town" and "mountains".
```javascript
{
  surface: { "town": [],
             "mountains": [] },
  freeLayers : {}
}
```

Example of a view with two surfaces "town" and "mountains". Additionally for the "mountains" surface the bound layer "ortophoto20015" is used.
```javascript
{
  surface: { "town": [],
             "mountains": ["ortophoto20015"] },
  freeLayers : {}
}
```

Example of a view with two surfaces "town" and "mountains". Additionally for the "mountains" surface the bound layers "ortophoto20015" and "schema" are used. Bound layer "schema" is 50% transparent.
```javascript
{
  surface: { "town": [],
             "mountains": [ "ortophoto20015",
                            {id: "schema", alpha: 0.5}] },
  freeLayers : {}
}
```

### Definition of Surface
The Map Surface Info is an object with read only properties. The map can be composed of several surfaces like terrain or city. The API allows you to hide or show these surfaces by setting the [Map View](#definition-of-view) parameter.

### Definition of BoundLayer
The Map BoundLayer Info is an object with read only properties. A bound layer defines geographic imagery to be mapped over a terrain surface. Each terrain surface can have more then one bound layer and bound layers can have various opacity levels. The API allows you to define bound layers  for map surfaces by setting the [Map View](#definition-of-view) parameter.

### Definition of FreeLayer
The Map FreeLayer Info is an object with read only properties.  You can include free layers into the map. Free layers are independent of the main surface stack. There are several types of free layers:
* Monolithic Mesh - simple textured mesh with no tiles and resolution levels (LODs).
* Tiled Mesh - multi-resolution tiled map surface.
* Monolithic Geodata - non-tiled vector features in the map like points, lines, labels, etc., can be styled.
* Tiled Geodata - tiled vector data with multiple resolution levels. Similar to OpenStreet map data but in 3D.
The API allows you hide or show these free layers by setting the [Map View](#definition-of-view) parameter.

### Definition of Srs
The Map Srs Info is an object with read only properties. SRS stands for Spatial Reference System. Its definition is similar to [Proj4 strings](https://trac.osgeo.org/proj/wiki/GenParms) with some additional extensions for vertical coordinates.

### Definition of Credit
The Map Credits Info is object with read only properties describing the credit.

### Definition of Coords
The coords is an array of the following values [Number x,Number y,Number z].

### Definition of Matrix
The 4x4 row major matrix (array of 16 numbers).

### Definition of Credits
The object with read only properties which informs about credits for the currently displayed map.

| Index | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| imagery | Array of Strings | [] | Array of credit ids.  |
| mapdata | Number | [] | Array of credit ids.  |

## More Examples

Display a map at specific position with specific map view:
```javascript
var browser = Melown.mapBrowser('map-div', {
    position: ["obj",14.82554328875602,50.29168884599104,"float",0,106,-47,0,219,55],
    view : {
               "freeLayers" : {
			"mapzen-all" : {}
		},
		"surfaces" : {
			"melown-benatky-nad-jizerou" : [],
			"melown-gtopo30-world" : [ "bmng08-world", "mapycz-ophoto-cz" ]
		}
    }
    map: "https://cdn.melown.com/mario/store/melown2015/map-config/melown/Bentky-nad-Jizerou/mapConfig.json"
});
```
Display a map and set the position and view programmatically:
```javascript
var browser = Melown.mapBrowser('map-div', {
    map: "https://cdn.melown.com/mario/store/melown2015/map-config/melown/Bentky-nad-Jizerou/mapConfig.json"
});

browser.on("map-loaded" : (function(){
    browser.setPosition(["obj",14.82554328875602,50.29168884599104,"float",0,106,-47,0,219,55]);  
    browser.setView({
               "freeLayers" : {
			"mapzen-all" : {}
		},
		"surfaces" : {
			"melown-benatky-nad-jizerou" : [],
			"melown-gtopo30-world" : [ "bmng08-world", "mapycz-ophoto-cz" ]
		}
    });  
}));
``` 