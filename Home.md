# Libraries

* Vulkan
* GLFW3
  * https://www.glfw.org/docs/latest/vulkan_guide.html
  * https://www.glfw.org/docs/latest/group__vulkan.html
* Vulkan Bootstrap

# Progress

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
* Visual Studio 2022
* CMake project
* etc...