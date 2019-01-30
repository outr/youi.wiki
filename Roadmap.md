## Features for 1.0.0 (Future)

* [ ] Optimization module
    * [ ] CSS merging, cleanup, minification, and optimization support.
    * [ ] HTML minification and optimization support.
    * [ ] Image validator and optimizer for production deployment.
* [ ] HTML caching in Local Storage for offline and faster cached loading
* [ ] Convenience functionality for deploying native applications
    * [ ] Windows
    * [ ] Mac
    * [ ] Linux
    * [ ] iOS
    * [ ] Android
* [ ] `NativeFont` to represent browser-rendered fonts
* [ ] Selectable Text in Canvas for copy/paste
* [ ] TextInput in Canvas for editable editable text
    * [ ] Editing features
    * [ ] Caret with customization support
    * [ ] Rich text segments
    * [ ] Multi-line support or explicit single-line support
* [ ] Stylized Components
    * [ ] Button
    * [ ] TextField
    * [ ] TextArea
    * [ ] Checkbox
    * [ ] RadioButton
    * [ ] ListSelection
* [ ] Update Components to only render when they need to (lazy rendering)
    * [ ] Disable rendering of offscreen or invisible components
* [ ] Update `UIExamples` to render using canvas and look a lot nicer
* [ ] `RichText` to render stylized text
    * [ ] DSL for cleanly representing
    * [ ] JSON format for inline, loading, and exporting
* [ ] Examples site and full cleanup of examples

## Features for 0.11.0 (In-Progress)

* [ ] Communication generation functionality
    * [ ] Support for server communication to generate RESTful endpoints
    * [ ] Support auto-generation of client or server if not annotations defined for implementation
    * [ ] Avoid lookups from falling through the cracks if no end-point is found
    * [ ] Better support for lookup of implementation (avoid package and naming matching as it's easy to mess up)

## Features for 0.10.0 (Released 2019.01.30)

* [X] Better ScreenState support
* [X] Proper Asynchronous and Non-Blocking Integration for HttpHandler and server implementations
* [X] Screen.register support to apply specific variable changes that set on activate and remove on deactivate
* [X] Better Server error logging (URL, request info, etc.)
* [X] Better support for Path instead of String where practical
* [X] Better RestfulHandler support for injection and multiple paths of data
* [X] Updated Communication to ignore non-public methods
* [X] Added Cookie support for SameSite
* [X] Created FormSupport for better UI form integration and functionality
* [X] Created Time.delay for cross-platform, asynchronous wait-state
* [X] History.anchor to support easier SPA integration
* [X] Updates and improvements to session functionality and configuration
* [X] Added init() and load() to ScreenManager for more consistent and page-specific state management
* [X] Better Error Handling support
* [X] Fixed bugs in Communication moving from proprietary format to JSON
* [X] Improvements to date header parsing
* [X] Added session support to HttpClient
* [X] Updated HttpClient to use an HttpClientConfig
* [X] Updated Server.init to return Future for better asynchronous startup functionality
* [X] Created basic Maintenance library to support application maintenance
* [X] Improved UI functionality to better support measured
* [X] Created HTMLTextInput
* [X] Better UI support for existing elements
* [X] Added proper binary support for WebSockets
* [X] Added session config support to forceSecure to work with proxied situations better
* [X] Added Modal trait for easier modal support in Bootstrap
* [X] Complete re-write of SessionManager to be simpler to implement, and more powerful to use

## Features for 0.9.0 (Released 2018.11.04)

* [X] Introduction of cross-support for HTML components and Canvas components interworking
    * [X] Removal of `Renderer` entirely and each canvas component has its own `html.Canvas` instance
    * [X] Integration of `z-index` as `depth` value
    * [X] Proper management of each component to position and size via HTML properties
    * [X] Proper layering and testing of theme support
* [X] Better text rendering performance with `CachedFont`
* [X] Support for "reload on ratio change"
* [X] Support for fixed zoom ratio for fixed applications that should not zoom
* [X] Better event support
* [X] Border
* [X] Ignore events
* [X] Overflow
* [X] RateLimited for updateTransform and updateRendering
* [X] Navigation between UI examples
* [X] Creation of a new logo
* [X] Major upgrade of URL support
* [X] Addition of Component.root
* [X] Shared core Component
* [X] Cross-platform support for HttpClient
* [X] Better support for error handling in HttpClient
* [X] Auto-retry support for HttpClient
* [X] HttpClient Interceptor functionality to handle before/after request/response
* [X] Fix client-side error support
* [X] HttpClient RateLimiter Interceptor
* [X] Added DNS override support for HttpClient (for implementations that support it)
* [X] Updating of JVMHttpClient to use OkHttp instead of Apache HttpAsyncClient
* [X] Simplification and optimization of Color
* [X] HTML support for fonts
* [X] Creation of GoogleFont integration with WebFontLoader
* [X] Server-side filtering and DSL for routing
* [X] Updated to latest version of dependencies
* [X] Updated HttpStatus to be represented as a case class
* [X] Added ValidationError support
* [X] Created Restful trait to more easily build server-side services
* [X] Early stage Bootstrap functionality support
* [X] Added HttpRequest.timestap to include knowledge of when the request was made
* [X] Creation of Dimension type
* [X] Added depth support for Component
* [X] Screen.title functionality to manage the browser's title
* [X] Better measuring support
* [X] Improvements to error support (proper traces) in Scala.js
* [X] Parallax scrolling support introduced
* [X] Created LocalStorage and SessionStorage functionality to simplify working with client-side storage and retrieval
* [X] General purpose Delta functionality in the server
* [X] Created ProxyCache to support local caching and serving of remote resources
* [X] Simplification of Session support
* [X] Added dom support for byName and oneByName
* [X] Updated ServerApplication.addTemplate to support Content lookup instead of requiring a java.io.File directory
* [X] Removed UI elements auto-firing overrides for attributes and styles
* [X] Preliminary EmailAddress support
* [X] Created BytesContent as a Content implementation to represent an Array[Byte]
* [X] Added math operators for Size

## Features for 0.8.0 (Released 2017.10.27)

* [X] Major cleanup and simplification of Component internals
    * [X] Migration back to `ui` module instead of `canvas`
    * [X] Inherent support for `devicePixelRatio` and `backingStoreRatio` to properly render scaled and HiDPI
* [X] `Drawable` core infrastructure
    * [X] `Font`
        * [X] Trait for multiple implementations
        * [X] OpenTypeFont
          * [X] Update to latest version of OpenType.js
          * [X] Fixes for consistent font height
        * [X] `WrapMode` (`None`, `Clip`, `Ellipsis`, `Hyphenate`, and `Word`) support
    * [X] `Text`
        * [X] Pre-defined and sized paths for text from `Font`
        * [X] Extend `Drawable` to allow explicit drawing
    * [X] `Image`
        * [X] Extend `Drawable` to allow explicit drawing
        * [X] `AnimatedImage` to support multi-framed images sequenced with delays between frames.
    * [X] `Video`
        * [X] Extend `Drawable` to allow explicit drawing
        * [X] Controls and information
    * [X] `Drawable` for most simplistic drawing functionality
    * [X] `Group` for simplistic child drawing functionality
    * [X] `Transformable` for mix-in of transformation matrix
    * [X] `Cacheable` for mix-in of pre-rendering to `canvas` instance
    * [X] `Clipped` for clipping the drawing area
* [X] `Component` re-design
    * [X] `ImageView` component
    * [X] `TextView` component
    * [X] `VideoView` component
    * [X] Cleanup of `Context` to better utilize `Path.fix`
    * [X] Update Path to utilize `Context`
    * [X] Improve `Path` rendering performance
        * [X] General optimizations
        * [X] Support `Path2D`
    * [X] Cleanup and re-working on `component` package and build on `Drawable` functionality to reduce complexity
* [X] Move `template` module into its own project
* [X] `Activate` support for checked and unchecked to work with checkboxes easily

## Features for 0.7.0 (Released 2017.09.25)

* [X] ScrollBar visual support
* [X] ComponentPaint for better integration of Image and Video painting
* [X] Paint.modified to support mutating paints
* [X] Widget as common root for canvas and hypertext Components
* [X] Layout migration to build on Widget instead of Component
* [X] Flow layout
* [X] Opacity on Component in Canvas
* [X] Create Component.actual for pre-multiplied values
* [X] Convenience functionality in HttpHandlerBuilder to create a restful end-point
* [X] Better error handling support in HttpClient
* [X] Event propagation in canvas
* [X] GoogleFonts integration
* [X] Streaming Content support in HttpResponse
    * [X] Convenience functionality for streaming ZIP
* [X] Fixes and improvements regarding proxying functionality
* [X] Update ServerApplication.addTemplate to work as proper fallback (not apply if content is already defined by another handler)

## Features for 0.6.0 (Released 2017.09.03)

* [X] Migration of `ui` module to be a cross-project instead of Scala.js only
* [X] Added RoundedRectangle to drawable functionality
* [X] Create `utilities` module for internal code generation and other external functionality
    * [X] Create `KeyBuilder` to support MDN standards generation of `Key` class from https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key/Key_Values
* [X] Update `Key` to use `KeyboardEvent.key` as mapping for better compliance to latest spec
* [X] Replace direct use of `KeyboardEvent` in hypertext and component with `KeyEvent`
* [X] Layout support in AbstractContainer
    * [X] VerticalLayout
    * [X] GridLayout
* [X] Update dom Template to utilize Profig instead of limiting to environment variable for load path
* [X] New `spatial` package to do matrix and other spatial math
* [X] Remove uPickle and rely exclusively on Circe for pickling
* [X] Add better functionality to build FormDataContent
* [X] Support multipart form posting in youi-client
* [X] Update URL interpolator to only accept literals for proper compile-time validation
* [X] DataTransferManager to provide better and more consistent drag-and-drop and file chooser functionality with directory support
* [X] Update Color to be an AnyVal wrapper to use the memory footprint of a `Long`
* [X] `Selection` HTML feature for rectangular and individual selection
* [X] Upgrade to direct canvas functionality instead of using Pixi.js
* [X] Border support in Component
* [X] Padding support in Component
* [X] Scrolling Container support
    * [X] Mouse support
    * [X] Touch support
* [X] AbstractContainer only draws children within viewable area for better performance
* [X] Support Client to Server basic logging for better information control from the server.
* [X] Upgrade to SBT 1.0
* [X] Texture, Gradient, and Video paint support
    
## Features for 0.5.0 (Released 2017.07.23)

* [X] TypedContainer for better hierarchical type-safety
* [X] Major cleanup and simplification of writing a web application
    * [X] Provide simple classes to extend for client, server, and shared
    * [X] SBT plugin to simplify build setup (especially management and sharing of generated JS)
    * [X] Ability to create an app with only three classes (client, server, and shared)
    * [X] Standardize Scala.js generation via SBT plugin
        * [X] output "application.js" to "jvm/src/main/resources/app/" path
        * [X] convenience functionality to inject Scala.js file into a handler
    * [X] Communication.connection should have a default implementation to avoid expecting it as an implementation
    * [X] Remove the necessity of SinglePageApplication by making optional configuration in the application
    * [X] Provide a mechanism to need only extend YouIApplication trait and Client/Server Application
    * [X] Remove necessary `cached` method implementation in ClientApplication
    * [X] Remove "main" method requirement entirely and use Profig as launching point
    * [X] Provide support in Screen to leverage io.youi.http for path matching functionality (URLMatcher)
    * [X] Create an example project (https://github.com/outr/youi-example)
    * [X] Add a getting started tutorial to the wiki
    
## Features for 0.4.0 (Released 2017.06.17)

* [X] Update Pixi.js facade to use JSDeps
* [X] On-demand rendering capabilities for exceptional performance
* [X] Workflow rendering tied to elements to allow pausing when invisible
* [X] CanvasComponent for specialized drawing using HTML5 Canvas
* [X] DrawableComponent to simplify and maintain stateful drawing backed by CanvasComponent
    * [X] Text integration using https://github.com/nodebox/opentype.js
    * [X] Complete SVG rendering support (Canvg)
* [X] Complete Paint functionality
    * [X] Fill integration
    * [X] Stroke wrapper
    * [X] Gradients
    * [X] Texture
    * [X] Color
* [X] HTMLComponent to render HTML components on top of Canvas with the same transformations
* [X] RectangularSelection tool
    * [X] Move and Resize Support
    * [X] Minimum and Maximum constraints
    * [X] Aspect ratio constraints
    * [X] Complete Touch support
* [X] Texture clipping support
* [X] Scale-9 Support
* [X] Basic Video Component
* [X] AbstractContainer to better support custom components and more explicit containers
* [X] ImageUtility
    * [X] Smooth and clean image resizing functionality
    * [X] File to Image loading with Future
* [X] SizeUtility for width/height scaling functionality
* [X] MouseWheel support in component
* [X] Snap Layout Management (ex. `Snap(b3).leftTo(b1.position.left).rightTo(b2.position.right).topTo(b1.position.bottom + 5.0)`)
* [X] Touch / Mobile support
    * [X] Proper drag support
    * [X] Pinch events
    * [X] Acceleration
* [X] Additional event support
    * [X] Upgraded Component events for multi-touch
    * [X] Long-press
    * [X] Double-click
* [X] ImageEditor
    * [X] Selection area
    * [X] Cropping
    * [X] Scaling
    * [X] Rotation
    * [X] Panning
    * [X] Upload local file
    * [X] Preview instances
    * [X] Complete Touch support
    
## Features for 0.3.0 (Released 2017.04.21)

* [X] Optimization: JavaScript merging, cleanup, minification, obfuscation, and optimization support.
* [X] Simplify connectivity / communication functionality
* [X] Hierarchical `update` calls to allow scoping of animations, graphical layout, and other functionality.
* [X] Complete re-write of JavaScript error logging and support.
* [X] Integration of basic HTML components for UI (Scala.js)
    * [X] Button
    * [X] Container
    * [X] ImageView
    * [X] Label
    * [X] TextInput
    * [X] TextArea
* [X] Integration of Pixi.js for more advanced UI functionality (Scala.js)
    * [X] Canvas / Integration with HTML
    * [X] Events
    * [X] Container
    * [X] Image
    * [X] Text
    * [X] Shapes
* [X] Animation and workflow functionality
    * [X] Task
    * [X] Action
    * [X] Temporal
    * [X] Parallel and Sequential
    * [X] Sleep
    * [X] Easings integration
    * [X] DSL
* [X] Layout Managers
    * [X] Core Support
    * [X] BoxLayout
    * [X] GridLayout
    * [X] FlowLayout

## Features for 0.2.0 (Released 2017.02.27)

* [X] Complete SSL support (binding and proxying)
* [X] Ajax Request / Response framework
* [X] XML Content Modification Streams for any XML / HTML content
* [X] Compile-time HTML injection into Scala.js from existing template
* [X] Shared Var - shared state modifiable on client or server
* [X] History Management convenience functionality (Scala.js)
* [X] YouIApplication to simplify client/server functionality
    * [X] General WebSocket connectivity support
    * [X] Communication support
    * [X] Streaming convenience functionality
    * [X] Pages functionality (JVM)
    * [X] Filter support on HttpHandlers
    * [X] Screens functionality (Scala.js)
    * [X] Receive JavaScript errors on server for logging
    * [X] Client auto reload on server stop / restart
* [X] Template features
    * [X] Includes
    * [X] Server for faster testing
    * [X] Real-time updates in browser
    * [X] LESS and SASS support
* [X] HTTP Client
    * [X] Basic HTTP request / response using abstraction
    * [X] Fully and properly asynchronous and non-blocking
    * [X] Restful support for case class serialization and deserialization

## Features for 0.1.0 (Released 2016.12.22)

* [X] Scala JVM and JS support
* [X] URL implementation offering good parsing and flexibility
    * [X] compile-time interpolation
* [X] Server abstraction with HttpRequest and HttpResponse allowing for multiple implementations
    * [X] Undertow implementation
* [X] HttpHandler prioritization and flow to allow handlers to build upon each other
* [X] IPv4 and IPv6 wrapper classes
* [X] TestServerImplementation for easy unit testing
* [X] Full Cookie support
* [X] Wrapper for standard ContentTypes
* [X] WebSocket support through abstraction
* [X] Proxying support and optional ProxyingSupport trait to be mixed into Server
* [X] Session support
* [X] Communication implementation supporting client and server with JVM and JS support