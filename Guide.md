This is where you can find guides and tutorials for Upscayl. 

### HELP US EXTEND THIS LIST BY SUBMITTING SUGGESTIONS IN [ISSUES TAB](https://github.com/upscayl/upscayl/issues)🙏🏻

## GPU ID:
The GPU ID is used to manually specify a Vulkan enabled GPU to be used for upscaling images. According to the Real-ESRGAN documentation, you can use this option even for multi-GPUs.
To find out the GPU ID, follow these steps:
1. Open Upscayl and upscale an image.
2. Go to the Settings tab and scroll down till you see the logs area.
3. You can now see all the GPU IDs available to you. As you can see from the image, 1 is Nvidia, 2 is llvmpipe and 0 is AMD Radeon.   
![image](https://github.com/upscayl/upscayl/assets/25067102/23aabc8d-9844-4366-b34b-e6eeb93385c7)
4. Now in the 'GPU ID' input box, you can enter:
`0`   
`1`   
`2`   
or even `0,1,2`
## Scale Option:
When you set the scale to x2 or x3 and try to upscale the images, your results might end up looking like this: 
<img src="https://github.com/upscayl/upscayl/assets/25067102/36e77967-8657-4439-8195-572c7a11ce74" width=500px>
This option is **experimental** because not all models support x2 and x3. 
All the default models only support x4. To use x2 and x3, you can get the compatible models from the [Custom Models Repository](https://github.com/upscayl/custom-models).