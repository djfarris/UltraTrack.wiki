![UTlogo](https://cloud.githubusercontent.com/assets/15645149/10930978/1fce9210-830f-11e5-9ebc-0d6a0442953a.png)


# Program Description #
UltraTrack 4.1 is a software program for tracking muscle fascicle length and orientation changes through sequences of B-mode ultrasound images. It implements an affine extension to an optic flow algorithm to track movement of the muscle fascicle end-points throughout the sequence of images. The underlying algorithm has been previously described and its reliability tested, but here we present the software implementation with features for: tracking multiple fascicles in multiple muscles simultaneously; correcting temporal drift in measurements; manually adjusting tracking results; saving and re-loading of tracking results and loading a range of file formats. The source code was written in Matlab (The MathWorks Inc.) and is available as well as standalone executable versions for MacOS and Windows platforms that do not require a MatlabTM license to be installed and run.

# Contributors #
UltraTrack was conceived and developed by Dr. Glen Lichtwark (The University of Queensland, Australia) and Dr. Dominic Farris (The University of Queensland, Australia) and incorporates (with permission) classes to implement an affine extension to an optic flow algorithm written by Dr. David Young (The University of Southampton, UK) 