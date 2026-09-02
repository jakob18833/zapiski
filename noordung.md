## Noordung Scada

### Functionalities

#### Basic idea
We are building a scada system, that will allow users to build a computation graph out of Blocks, which are either 
data source (Device), data processing (Transformer) or user interaction element, like button, slider, spedometer... (Widget) or 
variable, that will be used for scripting (Variable). 

The user will be able to connect these Blocks to describe a computation graph, and then build Compositions out of the available Widgets, which will serve as control panels.

With the usage of Variable blocks, user will be able to create custom scripts, that will execute when given criteria are met.

Extension system will allow users to define custom Blocks, that will be able to communicate with variety of common protocols and provide different mathematical functionalities, widgets etc.

User will be able to remotely connect to an instance of a running scada and control it. 


#### Components
Components are elements of the core, that can be extended by an extension. 

1. Block (element of the computation graph - device, widget, transformer)
2. Composition (collection of widgets, like a control panel)
(open for sth else to be extendable)



#### Core functionalities

1. Build
    1. Data flow
         - load config from a block
         - apply config to a block
         - create / delete a connection
         - create / delete a block
         - move elements around in DAQ graph
    2. Compositions
         - apply config to widget's block
         - move elements around
         - hide / show elements
         - interact with control widgets
2. Trace
    Monitor live data thru compositions
3. Record
    Record live data thru compositions


### Implementation details

#### The structure of the app and modules

* SPI is the inverse of the API
    in API you define interfaces and you implement them, others call them
    in SPI you define the interface, others implement them - you use their instances.

1. Core (hexagon) - implementation of services, gateways. Nobody compiles against it.
2. Driver ports - API for external actors. Core implements it, outsiders call it. BlockService, ConfigService, UndoService. Event subscriptions.
3. Driven ports - Core calls, outsiders implement. PersistencePort, TimeSeriesStorePort.
4. Extension SPI - interfaces that extensions can implement, core uses the instances. Block, BlockContext etc..
5. Adapters - external actors on the core, like UI, remote server etc.

How to organise into modules?

- scada-common: classes shared between all modules (uuid, DataPacket, DataPacketQuality, AtomSpec, InletSpec, OutletSpec etc..)
- scada-api: driver ports like BlockService, CompositionService, UndoService. Publishers.
- scada-spi: classes for extensions. Packaged with spiVersion. Block, Composition, BlockContext etc..
- scada-core: implementation of scada-api. BlockServiceImpl, Gateways, Pipelines.
- scada-provider: driven ports interfaces. PersistenceProvider, TimeSeriesStorageProvider, DaqEngineProvider etc..
- scada-bootstrap: the part that actually starts the application. Depends on all modules.

The rest of the modules that live outside of the core are not prefixed with scada. Examples could be gorilla-persistence, chronos-daq-engine etc.

#### Notes on architecture

Every Block, Composition, Connection etc.. will have its unique UUID.

We will use Hexagonal architecture. UI and external sources will be Driver adapters.
Core will expose its API though the following driver ports:

- Services (public API) will be responsible for a part of the domain, like BlockService, CompositionService etc. All the methods that are required to manage that part of the domain will be exposed as functions in these Se
- Services.
- Publishers (public API) will expose a way to listen to events of that part of the domain (config changes etc..). When joining to a publisher late, you receive a snapshot of the current state and then stream updates.That way, a change in UI will not update the UI itself, but rather just listen for the callback from core backwards. 


In itself, core will contain these features:
- Gateways (private) that will map UUIDs to actual objects. There will also be glue code that will connect objects to their factories thru UUIDs.
- Pipelines (private) are responsible for linear execution of events like config change, deletion of a block etc..

For its functioning, core will also specify driven ports. We will call them Providers. Providers function in a way similar to an SPI, where core will specify an interface or an abstract class to be implemented in another module. Examples include PersistenceProvider etc..

One important concept is unidirectional change flow.
All changes must propagate in the following order:
Adapter -> Service -> Pipeline -> Publisher -> all listeners update. There will be no eager updating.



#### Service example
Lets say we want to illustrate how a method updateBlockConfig would be implemented in core module.
4 things must happen when a directive is given to update a config of a block:
  1. Update the Block with new configuration
  2. Save the new config to persistence
  3. Add the command to the uno stack
  4. Send the update to the ConfigChangePublisher, which in turn fans out to its listeners. UI is one of them and updates some visual aspect of the block if neccessary.
BlockService's job is to validate this action and then create a Command describing it. That command is then sent to a BlockPipeline, which will apply the config.
The BlockPipeline job is to carry out all the other neccessary actions (persistence, undo, listeners), take care of atomicity and also enforce the order in case of multiple config changes hitting at the same time. 

In a similar fashion, the BlockConfigChangePublisher will also publish the changes one by one, only after the BlockPipeline has confirmed that the changes were written to disk.


#### UndoService
UndoService will consist of multiple uuid identified channels, each of them containing a linked list of Change objects. Multiple channels allow for a more flexible undo operation. Change object will contain 2 Commands, change() and inverseChange() that describe one atomary action. The UndoService will query the registry for which Pipeline object is the correct one to send this Change to.
UndoService will be implemented as a driver port, which will allow external actors to request an undo / redo on a given channel (UI undo button pressed, application must undo the last action).

The part of the service that will allow for adding new Change objects will be confined only to Core module.
If needed, the BlockContext / CompositionContext will include a way of adding Change objects. That way, extensions will be able to create their own undo channels for operation within their specific ecosystems.



#### Bootstrap module
One main module will exist, that will depend on everything. For v1.0, no dependency injection will be used. The bootstrap order is the following:
1. scada-provider (driven adapters): PersistenceProvider, TimeseriesStorageProvider, DaqEngineProvider
2. Initialize core, pass the instances of driven adapters into the constructor.
3. Run the ExtensionLoader and register its factories to core's gateways.
4. Instantiate driver adapters, passing the instances directly to their constructors.
5. Load the chosen project from persistence using PersistenceProvider

Shutdown happens in the same way, just reverse the order. 

#### Persistence loading

##### 1. App related configuration
   - app preferences
The easiest of the bunch. Just use a json shema and load them before loading up the project related configuration.

##### 2. Project related configuration
   - block instances and their configs
   - connections in the graph
   - variables and scripts
   - ui positions of nodes and connections in the graph
   - composition configurations
   - inlet and outlet settings


Storing to persistence happens while the application is running. Loading happens, when a project file is chosen to be loaded from.
Every object and relation between them is stored as a json file. 
Project uses a number of json files to store everything. The file paths are always relative and not global. 
Store version number of the persistence schema to allow for a compatibility check.

Loading happens primarily in 2 stages:
1. Load every instance of runtime objects - Blocks, Compositions, Change objects etc.. and register them with their respective gateways. In this stage, we loop through all types of objects that could be stored in persistence and do the following:
    - we read the uuid of the object and uuid of its factory
    - if the factory is not found, mark the object as tombstoned
    - load the PersistenceData that tells the factory all the information about the object it needs with Jackson
    - create a CreateObjectCommand (CreateBlockCommand etc..) and send it to the core. The core will handle correct loading and instantiation of the object.
2. Load the interactions between the objects - load lists / hashmaps from json and create the needed structure between the object, using their uuids as reference. In the same way as before, a Command is created and sent to the core.

Because of this, the PersistenceProvider will also act as a driver adapter to the core. 



##### 3. Live data
   - save the live data to disk. This is one that will be most difficult from technical perspective, as high data throughput must be achieved. Consider using something like Gorilla. This is a part of application that will not be included in v1.0 and will be fully fleshed out in the following versions.
    Things to remember: deltas of deltas for efficient storage of timestamps, xoring values to efficiently store similar values



#### Extension details

- Research into PF4J - separate classloaders per extension, to avoid dependency version clashes. Important for isolation between extensions. Important here is to keep the shared classes from scada-spi / scada-common parent first, so that instanceof checks still work.
- Use an SPI version check - if the extension's version and yours do not match, crash at start time. Extensions should be much more limited in what they can compile against - only the spi, which is not the entirety the core exposes to the driver adapters. Version the SPI explicitly (a spiVersion in the extension manifest, checked at load) so a mismatch fails at startup with a clear message instead of mid-operation with a linkage error.
- What happens if a block from a missing extension should be loaded into from persistence?
We need to "tombstone" it - mark it as missing. Only possible, if it was stored as json and not java serialization of the missing class.
- Containment of faults - run extensions in separate executors, to prevent one extension from bogging down scada. Every call to SPI from core should be wrapped in try / catch to prevent a bad extension from escaping.
- Design as if remote:
  everything crossing from SPI to extensions should be immutable data (serializable)

Extensions communicate with the core only through BlockContext — individual capability verbs (reportStatus, raiseAlarm, schedule, currentConfig, submitChange), never service objects. BlockContext as an interface will be specified in scada-spi and implemented in core. Every Block instance will receive one.

##### Extension DummyDevice example

Extension will extent Device and DeviceFactory from scada-spi. To the factory, it will add its specific type of the factory and other metadata, to be later identified when needed. When a factory is prompted to create a device, it will create an instance of DummyDevice and add to it the specific AtomSpec (which will in turn contain InletSpecs and OutletSpecs). That is the only thing the extension will do.

When device will actually be instantiated, the DevicePipeline will find the right factory for it, create it and then send it to DaqEngineProvider for proper initialization - it will build the actual Atom and Outlet instances with all the extra logic required for them to work.


##### Extension security

1. Extension specific folderji (tko kot android sandbox - FileAbstraction)
2. Določen folder / file (npr. .ssh/config)
   * required
   * optional
3. Celoten access - java.io.File / JNI

#### Data layer (backend)

Communication between Blocks happens through their respective Atom instances. Atom has a certain number of inlets, outlets and a internal wiring between the two sets. Every Inlet in turn specifies behaviour upon arrival of a data sample with 3 java objects:

- Consumer\<T\> sideEffect
Runs on every arriving value. May be {@code null} to specify no side effects.

- Function<T, ?> emitFunction;
  Maps the incoming value to the output emitted downstream. May be {@code null} to specify an identity function.

- private final Predicate<T> emitSwitch;
    Gates whether the result of {@link #emitFunction} propagates downstream.
    {@code true} = emit, {@code false} = suppress. If {@code null}, always emits.

Data layer is implemented as a driven port named DaqEngineProvider, which provides the instances of Atoms (later embedded into Blocks). An atom handles connecting itself to other atoms by itself right now, which must be changed in favor of the DaqEngineProvider handling connections.

If multiple inlets internally feed into one outlet, a syncType enum is used to discern the sync strategy. There are 2 main sync strategies - zip and merge. Connections outside the atom itself (inbetween atoms, external) havwe the limitation, that only one outlet can be connected to a given inlet. Outlet can be connected to multiple inlets though.

The basic data type which flows thru the graph is DataPacket, which has an Object[] of data, timestamp and quality and Class[] schema. For performance reasons, the the get() method on the data of DataPacket is unchecked cast. There will be an assert statement (development build only) which will help catch bugs that could arise from this. Also very important that DataPacket is immutable. 

Every internal as well as external connection made is checked in accordance to these schemas. If the types on the incoming side are not assignable from the types on the outgoing side, an exception is thrown.

This is the part that is already partially implemented. The BackendService exists as a module, and implements its own specific versions of Atom, Inlet, Outlet. Missing are good error handling, backpressure management and proper context switching.
- Error containment: Extension/user exceptions must never become Reactor error signals (an error permanently kills the edge). Engine-owned wrapper around every triad (emitSwitch, emitFunction, sideEffect): catch Throwable → FaultReporter (per-block strike counter, N strikes → faulted, outputs BAD) → emit withQuality(BAD) or drop. No onErrorContinue.
- Backpressure: per-edge, set at connect(). Two policies: CONFLATE (default, widgets) and BUFFER_BOUNDED(n) (overflow reported to FaultReporter, never silent). Recording taps never CONFLATE — engine refuses.
- Thread hops: publishOn only at extension-code edges (quarantine scheduler) and slow consumers (widgets; JavaFX FX-thread handoff lives here). 
- ZIP: bounded buffer (e.g. 256, drop-oldest → FaultReporter), never Reactor's unbounded default. Output: newest timestamp, Quality.worst.
- 


The actual data shuffling is done thru Java Reactor. Port signatures in scada-provider expose subscribe/callback methods; Flux and all Reactor operators appear only inside the chronos-daq-engine module. Sources of data (Devices) are Sinks.Many - hot fluxes. When an inlet connects to an outlet, a new flux is built out of the flux already in the outlet, but with one more layer of processing - emitSwitch, emitFunction and sideEffect are applied. In the case where this inlet is internally connected to a single outlet, the newly built flux is exposed directly on the outlet. In case of merging, a different flux is build, depending on the syncType of the Atom.

In this way, every sideEffect, emitFunction and emitSwitch works on a Scheduler, which is specified internally by the BackendService.



#### UI design

The primary UI interface is partially done in JavaFX, so the rest of the scada will stick to that and develop a desktop first app. 


### Vision for the future

In the future, scada should also support authentication for accessing a certain control panel (HMI), proprietary extension loader for paid extensions, support for web and mobile platforms, high throughput storage engine etc.. 

A new Backend engine can be built in C++ / Rust, with some sort of BackendCompatibilityService also being written for it in Java with the use of native function calls / Project Panama. As it is now, this is possible because the DaqEngineProvider does not expose its internals, the usage of Project Reactor is not leaked anywhere else.

Scripting will also not be supported in v1, but will come soon as it is a very important feature.