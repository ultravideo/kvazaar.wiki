This is a list of suggested topics for people who want to do add a component to Kvazaar but don't know where to start. It is by no means exhaustive so feel free to contact us by email or in IRC if you have a topic in mind.

The list is written mainly with students in mind, but anyone can choose to tackle any of these tasks. They vary in scope and difficulty, and many topics allow for both a basic solution and a more refined one that takes more work.

Actual topics of interest include, but are not limited to:
- Add features in C
    - Fractional pixel Motion Estimation (FME)
    - Test Zone (TZ) motion estimation (ME) algorithm
    - Fractional pixel Interpolation
    - Rate Distortion Optimization (RDO)
    - Rate Distortion Optimized Quantization (RDOQ)
    - Bi-directional prediction
    - Weighted prediction
    - Rate control (RC) 
- Parallelization (multithreaded execution)
    - Wavefront parallel processing (WPP) 
    - Tiles
    - Slices
- Optimizations with assembly code (utilizing x264asm library)
    - Sum of absolute differences (SAD) function
    - Sum of absolute transformed differences (SATD) function
    - Interpolation filter
    - Intra reconstruction
- Optimizations with OpenCL for GPU
    - SAD function
    - SATD function
    - Interpolation filter
    - Intra mode search
    - Motion estimation
    - Kvazaar extensions
    - Lossless coding
    - Internal 10bit coding
- Testing
    - Make more unit tests for Kvazaar components
