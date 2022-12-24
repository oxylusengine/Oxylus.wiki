Welcome to the Mavreas-Engine wiki!

***

### Loading Textures:
* PNG and JPG files are supported but not recommended. You should always convert your image files to KTX.
* Loading HDR files directly are not supported. You can only load them with converting to KTX files.
### Converting files to KTX
* For converting normal 2D textures you can use the `toktx` tool provided with [KTX-Software](https://github.com/KhronosGroup/KTX-Software) 
* For converting HDR files to cubemaps you can use [cmft](https://github.com/dariomanesku/cmft) with this command line:
``cmft --input "HDR_FILE.hdr" --filter none --outputNum 1 --output0 "hdr_file_hdr16f_cube" --output0params ktx,rgba16f,cubemap --generateMipChain true --dstFaceSize 512``
* Or for both purposes you can use [NVIDIA Texture Tools Exporter](https://developer.nvidia.com/nvidia-texture-tools-exporter)

***
Converting hdr environment maps can be done with [cmft](https://github.com/dariomanesku/cmft) like this:


