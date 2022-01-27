# Libraries

* Vulkan
* GLFW3
  * https://www.glfw.org/docs/latest/vulkan_guide.html
  * https://www.glfw.org/docs/latest/group__vulkan.html
* Vulkan Bootstrap
* ImGui
* imnodes

# Progress

## Introducing new values (enums) and objects, Adding Nodes via UI

* New values can be added easily thanks to `AttributeDrawer` visitor. Just add the new type `ValueRef` `std::variant` and overload `AttributeDrawer::operator()`
* New object nodes can be added easily thanks to `ObjectEditorNode::InputAddingVisitor`. Just add the new type to `ObjectRef` `std::variant` and overload `InputAddingVisitor::operator()` (and also `ViewerNodeDrawer::operator()` for ViewerNode to be able to debug/display its content)
* Press A to get a pop-up menu to choose from a list of nodes to add. Currently only MyStruct, YourStruct, and Viewer

![Vulkan Nodes 2022-01-26 23-27-23](https://user-images.githubusercontent.com/6636020/151292850-93f8dfe4-7fdd-48b2-af0b-115d752735d0.gif)

## Creating Links

* Use `ImNodes::IsLinkCreated` and `ImNodes::IsLinkDestroyed` to detect creation and deletion of links
* `ViewerNodeDrawer` visitor to Draw given attributes in `ObjectViewerNode`
* `ViewerInputAttribute`'s `ObjectRef` is not optional, allowing viewer node not show anything when nothing is connected
* `Graph::AddLink` abstraction that updates `ViewerInputAttribute`'s `ObjectRef` based on connected output. (if already connected, disconnects first)

![Vulkan Nodes 2022-01-25 02-35-39](https://user-images.githubusercontent.com/6636020/150932881-b9d888dc-969e-4c1b-94a4-b6affeb86395.gif)

## Object Viewer Node

* My goal is to have one Node per Vulkan CreateInfo struct which'll output the object
* To achieve that Vulkan Nodes should be able to create a editing UI for arbitrary struct (not necessarily auto-generated)
* An Attribute can be `ValueAttribute` or `ObjectAttribute` inheriting from the same `AttributeBase`
* A Node can be `Node` or `ObjectViewerNode`. Former has a vector of `ValueAttributes` as `inputs` and a single `ObjectAttribute` as output. Whereas `ObjectViewerNode` has only a single `ObjectAttribute` as input. Goal of `ObjectViewerNode` is to debug visualize content of every regular node. (Maybe `ObjectEditNode` is a better name for `Node`. Later, for each Vulkan struct I can have a ObjectEditNode, which, even later, can, somehow, be code-generated.)

![image](https://user-images.githubusercontent.com/6636020/149083378-715d46aa-2f0e-4c9a-bf28-2dc9cf5d0644.png)

editing "MyStruct1" node updates the values in "Viewer" node too, since they refer to the same object in memory!

## UI Generation for Attributes

* Trying to figure out how to build a mechanism that is going to create a Node for manipulating a struct without much boilerplate code.
* I want the UI rendering logic to loop over attributes (which can be int, enum, string etc) and draw a corresponding UI. And manipulating the UI will update members of a struct.
* https://github.com/vug/vulkan-nodes/commit/697935882df15267a35363296d7df230c2b65f71 demonstrate two ideas (learned the inheritence based solution from [stl \- std::variant vs pointer to base class for heterogeneous containers in C\+\+ \- Stack Overflow](https://stackoverflow.com/questions/59784261/stdvariant-vs-pointer-to-base-class-for-heterogeneous-containers-in-c))
  * One is to use a vector of `shared_ptr` to `BaseAttribute` and each derived attribute class is basically a reference to a primitive.
  * Other is to use a `variant` of `reference_wrapper`s to primitives. This way no abstract class and derived classes are needed. Less boilerplate code.

![image](https://user-images.githubusercontent.com/6636020/148705207-b16ba663-ab41-4bda-8aa5-5512317ac20a.png)

## ImNodes
* Added https://github.com/Nelarius/imnodes as a dependency
* Unfortunately that project didn't have any CMakeLists or vcpkg and I did not want to waste time on preparing CMake commands to download the code from GitHub, make it into a library and add it to the project. Therefore, just copied the project files under new `dependencies/` folder.
* Defined a simple Graph structure where each entity has an id (graph has a counter to keep track of things) and a simple NodeEditor class that visualizes that graph via ImNodes (by looking at provided examples). So far, so good!
* Next is 
  * to choose a simple Vulkan CreateInfo struct, and create it using ImNodes. 
  * Also should learn about graph persistence (how to serialize and store it, and load it and recreate objects etc.)

![image](https://user-images.githubusercontent.com/6636020/148496226-1b34ac92-7281-4c6a-b494-29f741820481.png)

## `VulkanContext` and ImGui
* Added ImGui with Vulkan and GLFW backends and with docking-experimental branch to the project as dependency
* Improved `VulkanContext` abstraction using VkBootstrap library. 
  * It's a single object that exists for the whole life-time of an application that holds references to Vulkan objects needed to draw a simple scene
  * Objects such as instance, physical device, device, swapchain (with recreation logic for window resize), queues, queue family indices, swapchain framebuffer images, a RenderPass compatible with swapchain framebuffers etc.
  * Will also have an immediate command submission, single frame synchronization abstraction (user just submits commands per frame), functionality for uploading meshes and textures, per frame uniform buffer, per drawcall push constant...
  * Maybe some default scenes: 1) clear value manipulation, 2) triangle w/o mesh 3) simple mesh 4) textures
  * this can become of its own project later!

![image](https://user-images.githubusercontent.com/6636020/148264078-ddab6283-5ea4-45d4-ae64-c1fc8fff9924.png)

## First Commit

Exact output of Vulkan Bootstrap example project:

![Screenshot 2022-01-03 042321](https://user-images.githubusercontent.com/6636020/147915633-ced079d2-1824-4cdd-96ca-249bcea24714.png)

# Starting the project

I had some knowledge in preparing a development environment for a Python project. How to create a virtual environment for a new project, how to install libraries with given versions for that project only using project manager and a "requirements" file etc. My first attempt to switch that kind of an environment in C++ was to use CMake for everything from build to package management. Learned how to fetch source code and install vendor/dependency libraries but doing package management via CMake is awkward. FindPackage is more meant to be used for Unix-like environment where libraries are globally installed etc.

I started this project by introducing a package manager to my toolset, and found vcpkg easy on Windows.

## Vcpkg installation

* `git clone https://github.com/Microsoft/vcpkg.git`
* in vcpkg folder, run `.\bootstrap-vcpkg.bat`
* Add two environment variables (See https://github.com/microsoft/vcpkg/blob/master/docs/users/config-environment.md)
 * `VCPKG_ROOT` to vcpkg folder. An example: `C:\Users\vug\dev\vcpkg`
 * `VCPKG_DEFAULT_TRIPLET` to `x64-windows`
* with `VCPKG_ROOT` set our project configuration can be independent of absolute path for vcpkg. See https://docs.microsoft.com/en-us/cpp/build/cmake-presets-vs?view=msvc-170#enable-vcpkg-integration

More on CMakePresets
* https://docs.microsoft.com/en-us/cpp/build/cmake-presets-json-reference
* https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html

* Only developed on Windows so far. Did not introduce any platform specific code, but it might not work as it is on any other platform.
* `git clone https://github.com/vug/vulkan-nodes`
* I use Visual Studio 2022 with "Desktop development with C++" Workload enabled in Visual Studio Installer. If you want to have an IDE independent CMake development please see https://vcpkg.io/en/getting-started.html

* Visual Studio 2022
* CMake project
* etc...