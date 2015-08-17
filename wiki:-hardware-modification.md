### Hardware Modification ###
--
Continuing to update details...

--------------------------------

#### Background and Motivation 
When we take a critical look at the hardware involved in building a stereo camera, we quickly discover that there are only a few components involved in building an effective, yet inexpensive, stereo camera. These include: 
1. camera
2. optics
3. mount
4. high-level processing

Depending on what your requirements are, most of these categories can be met with very little effort via off-the-shelf solutions. For a great general solution, you can probably find a well designed component for about $300. For the very innovative users, this project might act like a spring board into developing something truly unique. The cost of this module is about $20-30 to build.

The motivation of [stereo_cyclops](https://github.com/hhony/jetbot/tree/master/stereo_cyclops) is innovate the field of robotics. Also, the point is to provide initiative towards maturing of the field of robotics for the open source community. 

#### References
1. [The EyeWriter project](http://www.instructables.com/id/The-EyeWriter-20/step9/Hacking-the-PS-Eye-camera-VSync/) - helping impaired people write by tracking eye movement.
2. [Ben Nitkin](http://nitkin.net/2014/1/divergence-mapping-mark-ii) - nice guy. Used on his robot project for his capstone EE.
3. Several forum threads:
  1. [nuigroup 9628](http://nuigroup.com/forums/viewthread/9628/P0/)
  2. [nuigroup 12445](http://nuigroup.com/forums/viewthread/12445/#66879)
  3. [codelaboratories](https://codelaboratories.com/forums/viewthread/462/#1564)

#### Summary of Hardware Modification
The PS3eye is easily synced with a very tiny solder, which might involve a microscope (and trained set of hands) for some hacks. I was able to successfully solder mine together without a microscope and a lot of flux, but there is some serious hacking involved.

Depending on your model of PS3eye, the location of the hardware sync points may have changed during a PCB layout shift. So, you have to do your homework, for any serious hacking to occur. The point of this write-up is to inform you of what needs to happen. The implementation is completely up to you.

There are two key features: 
* VSYNC
* FSIN

Cross referencing the documentation of the chip is also recommended before finalizing your solder location choices. The actual solder location size is about 1mm wide, and will require that you remove some solder mask to gain access.

#### Recommended Hacking Materials
1. #00, #0, #1 Philips and flat-head screwdriver
2. wire wrap gauge wiring
3. oscilloscope much greater than 60MHz (that's way too slow). 
4. flux, 1/32" soldering tip (at greatest), and I suggest 0.015 solder
5. xacto blade (with handle is better), this is a very small PCB via
6. if you don't have a steady hand, ask for help on this one

#### Steps to success
Above all, you should have a clean workspace before you intend to open the camera. As a warning, I would at least have a project box available, if you do not intend to complete this project in an afternoon. Planning will be key, because you will not want to leave exposed camera sensors for any length of time to collect dust and dirt.

After you're ready to start:

1. Follow the steps in the [Eyewriter instructable about opening the case](http://www.instructables.com/id/The-EyeWriter-20/step8/Hacking-the-PS-Eye-camera-preparing/).
2. After you gain access, do not completely remove the PCB until you are read to solder and transfer to your 3D printed case.
3. Connect VSYNC of one camera to FSIN of the other camera
4. Tie the grounds of the two cameras to the mount (or robot body ground). Leaving it floating can and will cause issues with keeping frames in sync (from my experience).

And whoo hoo! Done.

