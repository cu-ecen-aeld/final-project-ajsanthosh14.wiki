# Overview  

This page provides an overview of Santhosh's contribution to the AESD Final Project - BeagleBone Black Broadcaster.

This covers the development, compiling, and testing of GStreamer pipelines and applications to stream videos over the network with various protocols.

* Ubuntu virtual machine set up to work as both GStreamer UDP source and sink.
* Built and tested UDP unicast pipelines to stream video-only files to stream on  VM and BeagleBone Black.
* Built and tested UDP unicast pipelines to stream audio + video files to stream on  VM and BeagleBone Black.
* Built and tested UDP multicast pipelines to stream video-only files to stream on  VM.
* Developed GStreamer reverse pipelines to receive and view the videos being broadcasted.
* VLC setup on the client with the support of sdp files and/or open network setup.
* Development of the server application to broadcast video from Beaglebone black.
 
# Video Outline

Video link:

TODO:

## Challenges

* Understand the working of the GStreamer pipeline's elements and their properties.
* Sending two different queues of encoded video and audio content of a video file, was resulting in video and audio syncing at the client end. 
* Demuxing the video and audio to two different queues and phrasing those with GStreamer elements and muxing them back to send it over the network in one queue.
* Even though the built pipelines were able to run successfully on the virtual machine, the same were failing on the hardware.
* GStreamer reverse pipelines were unable to parse the audio+video streams because of filtering issues.
* 

## Lessons Learnt 

TODO: