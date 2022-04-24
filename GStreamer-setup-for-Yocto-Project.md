## Overview
This page includes the procedure involved in setting up the Yocto build to fetch the necessary contents required to support the GStreamer framework within the Yocto project. Once the build is successful with the GStreamer packages and plugins installed, it can be verified with some command-line examples and scripts provided in the test section of the page.

## Introduction
### GStreamer
GStreamer is a library for constructing graphs of media-handling components. The applications it supports range from simple Ogg/Vorbis playback, audio/video streaming to complex audio (mixing) and video (non-linear editing) processing.

GStreamer is released under the LGPL. The 1. x series is API and ABI stable and supersedes the previous stable 0.10 series. Both can be installed in parallel.

It works with all major operating systems like Linux, Windows, Android, and iOS. GStreamer uses its [plug-ins](https://gstreamer.freedesktop.org/documentation/plugins_doc.html?gi-language=c) to provide codecs, support for multiple container formats, filters, etc.

[Read more..](https://gstreamer.freedesktop.org/)



This page content is related to the build and use of GStreamer in Yocto Project distribution running on an ARM hardware architecture i.e, [BeagleBone Black](https://beagleboard.org/black)

This example deals with:
* [Yocto Project](https://www.yoctoproject.org/) (hardknott)
* [GStreamer 1.0](https://gstreamer.freedesktop.org/documentation/tutorials/basic/index.html?gi-language=c)


## Build a custom Linux distribution with Yocto Project to support the GStreamer multimedia framework

### Step 1: Setup Yocto build environment

Since we already have a Yocto build environment setup from [Assignment-6](https://github.com/cu-ecen-aeld/final-project-jasan2303/tree/b1cc2a79a335646d3bac8ec6dae4d122c5b0d24c), we'll just clone the working Assignment-6 repository locally or continue with the Assignment-6 local repository (if there is no modifications have occurred later Assignment-6)

Clone meta-layers of utility  

`$ git clone — branch hardknott https://github.com/openembedded/meta-openembedded.git`

`$ git clone — branch hardknott https://github.com/openembedded/openembedded-core.git`

`$ git clone — branch hardknott https://github.com/meta-qt5/meta-qt5.git`  
This adds the meta-layer which supports running Qt cross-platform applications on the device

Note: We can find all the multimedia recipes inside `poky/meta/recipes-multimedia`


Step 2: Source Poky and the necessary layers to build the GStreamer 

Step 3: Modify the content of the 'bblayer.conf' file inside the 'conf' directory

Step 4: Modify conf/local.conf to specify the features

Step 5: Build the Yocto Image 

Step 6: Deploy the .wic Image file to the micro SD card

## Test GStreamer

TODO: 
     1. Verify the plugins  
     2. fakesink test  
     3. Test with videotestsrc (with HDMI)  
     4. Simple example to test a video only pipeline with openGL  
     5. Link to explore examples from project repo and their description  

## Further reading 
[Advanced GStreamer topics](https://github.com/cu-ecen-aeld/final-project-ajsanthosh14/wiki/Gstreamer-Advanced-Topics)
[This page reference](https://medium.com/swlh/build-and-use-gstreamer-with-yocto-project-and-beaglebone-black-217d6822476d)
     

