Reference for streaming frames over a network: [pyimagesearch.com](https://www.pyimagesearch.com/2019/04/15/live-video-streaming-over-network-with-opencv-and-imagezmq/)  
  ^ This shows how to get video frames over a network via a camera + Raspberry Pi. I don't currently have a Raspberry Pi and the Elegoo Uno and Particle Argon kits, that I do have, do not have USB compatibility which would be needed to work with the the camera I have available. So this will be tethered.   

`pip install opencv-contrib-python`  
  [OpenCV Tutorials](https://docs.opencv.org/master/d9/df8/tutorial_root.html)

`pip install pyzqm`  
  [PyZQM Tutorial](https://zeromq.org/languages/python/)  for sending & receiving messages over network  
^ I dont need this bc I'm not sending over a network. Yay tethered life.

`pip install imutils`  
[imutils](https://github.com/jrosebr1/imutils/tree/df65a77087548b5952431cc8006d66bcca7b1abc)  
Looks like cool image processing functions. Note: May need to install a few other dependencies for this to work according to the README.

