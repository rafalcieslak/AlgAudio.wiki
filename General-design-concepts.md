This page contains fundamental principles that shall be held during the development process, as well as design decisions that were made at some point.

### General concept

AlgAudio is meant to be an efficient and simple to use data-flow based audio processing framework. It should be similar to tools like MAX/MSP or PureData in that it is operated by choosing blocks and interconnecting them with audio or signal carrying connctions, but unlike existing frameworks it should not bother the user with elemental blocks such as addition or multiplication, but feature only complex modules which represent a multi-purpose audio effect, synths, etc. This way the user will be given much less freedom, and the framework will be significantly less flexible, but it will be much easier to use for those musicians who do not wish to learn the theory of sound processing. It also happens that such higher-level approach should make the framework much faster to use, so that complex processing units can be build much quicker than if they were build from atomic elements.

### Postulates

- It is of the highest priority that the user interface of AlgAudio should be extremely easy to learn.
- The usefulness of this software relies significantly on the wideness of the range of available modules. Each module (a connectible block) should represent a complete processing unit. Modules that have minimum functionality shall be avoided if possible.
- The modules shall be configurable in real-time by the use of sliders, toggles and other applicable UI elements.
- It should be possible to control the UI (including sliders) with the use of external hardware controllers (e.g. MIDI).
- It shall be possible to control the software with external applications, using popular protocols such as MIDI or OSC.
- The full internal configuration of a module should not be exposed to the user, if possible. The less the user has to know about a module to use it, the better.
- For developers, it should be easy to implement new modules without modifying the core source code.
- It should be possible for third parties to develop their own modules.
- The software should be cross-platform. It shall run on at least these platforms: Microsoft Windows, Linux, OS X.

### Design decisions

- SuperCollider shall be used as the audio processing server.
- The modules shall be implemented as a collection of pairs [shared library, metadata in text file]. The shared libraries will be dynamically loaded at runtime. They can contain any code that can be both perform internal module calculations, as well as expand application functionalities.
- A module definition should consist of at least:
  1. A piece of SC code, defining an SC synth (It's optional, see iii.).
  2. Metadata concerning that synth's arguments (type, range).
  3. Optionally, a link to a shared library file and a class within it, which can be used to expand the module. In such case, it may make sense for such module to not have any SC code).
  4. Module metadata (name etc.).
  5. GUI description, and other instructions on how the graphical representation of the module shall be drawn.
- The module code (loaded from a shared lib) should be capable of any desired interaction with the host application. This includes displaying custom windows, specifying custom module UI elements, reacting on parameter changes in a custom way, subscribing to global timer events.
- SDL2 shall be used to display graphics.
- Module metadata will be stored in an XML-formatted file, the exact schema is TBD.

### Example module definition

This file should contain a commented example of module definition: [example.xml](https://github.com/rafalcieslak/algAudio/blob/master/modules/example.xml)

It is only an overview, but it should give a pretty good idea of what to expect once the schema will be specified.

### Stuff to remember

- splash screen audio config & module selection
- supernova support
- slider binding
- double/poly patches (self-managed canvas?)
- audio display (spectrogram, ...)
- horizontal ui