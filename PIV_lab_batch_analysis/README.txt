PIVLAB BATCH ANALYSIS
README AND PARAMETER REFERENCE
============================================================

OVERVIEW
--------

This MATLAB workflow performs batch particle image velocimetry (PIV)
analysis on experimental AVI and MOV videos using PIVlab's MATLAB
functions. The main batch script searches specified folders for videos,
creates or applies a cylinder mask when requested, processes consecutive
image pairs, saves the resulting velocity fields, and optionally creates
summary plots.

The workflow is organized around one batch script and several supporting
functions:

    PIVlab_batch_script.m
        Main user-facing script. Defines folders, experimental settings,
        PIV settings, masking options, and plotting options. Loops through
        the videos and calls the processing and plotting functions.

    run_PIV_analysis.m
        Performs the frame-by-frame PIV processing. This function handles
        image preprocessing, PIV correlation, vector post-processing,
        derived flow quantities, and assembling the results structure.

    create_mask.m
        Creates a cylinder mask automatically by detecting dark circular
        objects in the first video frame.

    create_mask_by_draw.m
        Allows the user to draw one or more circular masks manually.

    graph_u_vel_y_direction.m
        Creates a cross-channel velocity profile for a no-cylinder/free-flow
        case and plots time-averaged velocity and vorticity fields.

    graph_one_bucket.m
        Creates plots for an experiment containing one cylinder, including
        velocity vectors, time-averaged vorticity, and streamlines.

    graph_two_buckets.m
        Creates plots for an experiment containing two cylinders, including
        time-averaged streamwise velocity, vorticity, and streamlines.

    make_streamwise_vel.m
        Separate utility for loading saved PIV results and extracting a
        streamwise velocity profile. This function is not called by the
        supplied batch script.

NOTE: The main script included in the supplied folder calls a function
named create_mask_emma when num_cylinders > 0. That function is not among
the supplied files. The folder contains create_mask.m and
create_mask_by_draw.m instead. Before running the workflow, update the
main script to call the intended masking function, or add the missing
create_mask_emma.m file. The intended automatic/manual masking choice
should be confirmed rather than assumed.


REQUIREMENTS AND SETUP
----------------------

1. MATLAB
   The code is written for MATLAB and uses MATLAB functions for video
   reading, image processing, interpolation, plotting, and numerical
   calculations.

2. PIVlab
   The PIVlab source folder must be available locally. The main script
   adds the PIVlab folder and its subfolders to the MATLAB path using
   addpath(genpath(...)).

3. MATLAB toolboxes/functions
   The supplied code uses functions including VideoReader, imadjust,
   rgb2gray, imgaussfilt, imfindcircles, drawcircle, createMask,
   visboundaries, and image/plotting functions. Some image-processing
   functions require the Image Processing Toolbox. Availability of
   functions such as drawcircle depends on the MATLAB release.

4. Folder paths
   Update project_root and folders in the main script to match the
   directories on your computer. The supplied script contains Windows
   paths specific to the original computer and will not work unchanged
   on another machine.

5. Video format
   The batch script searches each listed folder for files ending in
   .avi and .mov. Other formats are not included in its file search.


HOW TO RUN THE ANALYSIS
-----------------------

1. Download or clone the repository and place the PIVlab source folder
   where it can be found by the path set in the main script.

2. Open PIVlab_batch_script.m in MATLAB.

3. Update the folder paths and experimental/PIV parameters in the
   PROCESSING SETTINGS section.

4. Choose the cylinder configuration using num_cylinders:
       0 = no cylinder
       1 = one cylinder
       2 = two cylinders

5. Choose whether to generate plots using graph_results.

6. Choose whether to process videos again or load existing result files
   using matfile_exist. See the parameter reference below.

7. Run the main script. The script searches the specified folders,
   processes each AVI/MOV video, saves a MATLAB .mat results file, and
   generates plots when requested.

For each video, the script constructs a result filename using the video
base name followed by "_PIVlab.mat". Results are saved in the same folder
as the source video.


MAIN SCRIPT: USER-ADJUSTABLE PARAMETERS
---------------------------------------

The following parameters are defined in the main batch script.

project_root
    Description:
        Path to the project directory containing the PIVlab folder.

    Example:
        project_root = 'D:\project_folder';

    Guidance:
        Change this to the location of the project/PIVlab installation
        on your computer. The script uses this path to add PIVlab and
        its subfolders to the MATLAB search path.

folders
    Description:
        Cell array containing the directories to be batch processed.

    Example:
        folders = {'D:\experiment_1', 'D:\experiment_2'};

    Guidance:
        Add one directory for each experimental condition or video
        collection. The script searches each directory for .avi and
        .mov files. It does not recursively search subdirectories.

calibration
    Description:
        Spatial calibration in millimeters per pixel (mm/pixel).

    Example:
        calibration = 1/6.39;

    Physical meaning:
        Converts image displacement in pixels into a physical distance.
        For example, 1/6.39 mm/pixel means that one pixel represents
        approximately 0.1565 mm in the experiment.

    Guidance:
        Determine this value from the experimental image calibration.
        Use the same calibration for videos recorded with the same camera
        setup, magnification, and image resolution. Recalibrate if the
        camera position, lens, zoom, or image scaling changes.

    Important:
        The processing function converts this input from mm/pixel to
        m/pixel internally by multiplying it by 0.001.

dt
    Description:
        Time interval between consecutive video frames, in seconds.

    Example:
        dt = 1/30;

    Physical meaning:
        PIV calculates particle displacement between two images. Dividing
        the calibrated displacement by dt converts the result into
        velocity (m/s).

    Guidance:
        For video recorded at a constant frame rate, dt is normally the
        reciprocal of the frame rate. For example, 30 frames per second
        corresponds to dt = 1/30 s. Use the actual time between the
        consecutive frames being analyzed.

interrogationarea
    Description:
        Size of the initial PIV interrogation window, in pixels.

    Example:
        interrogationarea = 64;

    Physical meaning:
        PIV divides each image into interrogation windows and determines
        the displacement of particle patterns between the two frames.
        The interrogation area is the pixel width/height of the window
        used for the first PIV pass.

    Effect of changing the value:
        - Larger windows contain more particle images and can make
          correlation more robust when particle images are sparse or
          displacement is relatively large.
        - Smaller windows provide finer spatial resolution and can better
          resolve smaller flow structures, but may contain too few
          particle images or produce less reliable correlations.
        - The best value depends on particle density, image quality,
          expected displacement, and the smallest flow structures of
          interest.

    Guidance:
        Choose a window that contains enough identifiable particle
        images while retaining the spatial resolution needed for the
        experiment. The supplied script uses 64 pixels as its example
        setting; this is not a universal recommendation.

smooth
    Description:
        Enables or disables additional smoothing of the velocity fields
        before the derived flow quantities are calculated.

    Values:
        0 = disabled
        1 = enabled

    Physical/computational meaning:
        When enabled, the processing function applies misc.smoothn to
        the filtered velocity fields before calculating vorticity, shear
        rate, strain rate, and divergence.

    Effect of changing the value:
        Smoothing can reduce small-scale noise in velocity gradients.
        However, excessive smoothing can also weaken real gradients,
        shear layers, and small vortical structures.

    Guidance:
        Compare smoothed and unsmoothed results before choosing a value.
        The supplied main script sets smooth = 0.

smoothfactor
    Description:
        Controls the smoothing strength passed to misc.smoothn when
        smooth is enabled.

    Example:
        smoothfactor = 50;

    Implementation:
        The processing function passes smoothfactor/10 to misc.smoothn.

    Effect of changing the value:
        Larger values increase the smoothing parameter passed to the
        smoothing function. The precise response depends on the
        misc.smoothn implementation and its parameter convention.

    Guidance:
        This parameter has no effect when smooth = 0. Do not assume that
        a larger value is always better; check whether relevant flow
        features are being removed.

ROI
    Description:
        Rectangular region of interest (ROI) used during image
        preprocessing and PIV analysis. The format is:

            ROI = [x, y, width, height]

        The coordinates are in image pixels. x and y identify the
        upper-left corner of the rectangle; width and height specify
        its dimensions.

    Example:
        ROI = [40, 370, 1880, 360];

    Full image:
        ROI = [];

    Physical/computational meaning:
        Restricts the image region used for PIV processing. This can
        exclude unwanted image areas, reflections, walls, or regions
        outside the experimental test section.

    Guidance:
        Make sure the ROI contains the entire flow region needed for
        analysis. The ROI must be appropriate for the image dimensions.
        Use [] to process the full image.

MASK
    Description:
        Mask identifying image regions that should be excluded from
        PIV analysis, such as solid cylinders or other objects.

    Example:
        MASK = [];

    Physical meaning:
        A mask prevents the PIV calculation from treating the masked
        object/background as a region containing valid particle motion.

    Guidance:
        An empty mask means no separately supplied object mask is
        applied. When cylinders are present, the main script attempts
        to generate a mask before calling the PIV processing function.
        Check the resulting mask visually to ensure that it covers the
        solid object without unnecessarily excluding surrounding flow.

graph_results
    Description:
        Controls whether the plotting functions are called after PIV
        processing.

    Values:
        0 = do not generate the summary plots
        1 = generate the summary plots

    Guidance:
        Set to 0 when only the PIV results are needed or when processing
        a large number of videos without generating figures.

bucket_diam
    Description:
        Physical cylinder diameter, in meters.

    Example:
        bucket_diam = 0.03;

    Physical meaning:
        Used by the plotting functions to normalize spatial coordinates
        by the cylinder diameter. The resulting axes are expressed as
        x/D_b and y/D_b.

    Guidance:
        Enter the physical diameter of the cylinder in meters. This
        parameter is used for plotting/normalization and should match
        the geometry in the experiment.

interp
    Description:
        Interpolation level used by the plotting functions when
        interpolating velocity, vorticity, and coordinate matrices.

    Example:
        interp = 1;

    Implementation:
        The plotting functions call interp2(matrix, interp). In MATLAB,
        the second input to this form of interp2 is the interpolation
        refinement level (number of subdivisions per original grid
        interval is 2^interp), not a direct multiplier for the total
        number of grid points.

    Effect of changing the value:
        Increasing interp produces a more finely sampled interpolated
        grid for plotting. It does not add new experimental information
        or improve the original PIV spatial resolution.

    Guidance:
        This parameter is mainly for visualization and subsequent
        plotting calculations. It should not be interpreted as a change
        to the original PIV interrogation-window size.

num_cylinders
    Description:
        Selects the geometry-specific plotting workflow and determines
        whether the main script attempts to create a cylinder mask.

    Values:
        0 = no cylinder
        1 = one cylinder
        2 = two cylinders

    Guidance:
        Set this to match the number of cylinder objects represented by
        the mask and experimental configuration. The value also selects
        graph_u_vel_y_direction, graph_one_bucket, or graph_two_buckets.

matfile_exist
    Description:
        Determines whether the script performs PIV processing or loads
        an existing results file.

    Values:
        0 = process the video and save a new .mat file
        1 = load the existing .mat file

    Guidance:
        Set to 0 when processing videos for the first time or when
        changing PIV parameters and needing to regenerate the results.
        Set to 1 when the corresponding *_PIVlab.mat file already exists
        and you only want to regenerate plots.

    Important:
        When set to 1, the expected .mat file must already exist in the
        same folder as the video and must have the expected filename.


PIV PROCESSING PARAMETERS
-------------------------

The following parameters are defined inside run_PIV_analysis.m rather
than in the main batch script. They can be adjusted in that function.

PREPROCESSING

clahe
    Description:
        Enables or disables contrast-limited adaptive histogram
        equalization (CLAHE) in PIVlab preprocessing.

    Current setting:
        clahe = 1;

    Meaning:
        CLAHE enhances local image contrast so particle images may be
        easier to distinguish from the background. It operates locally
        rather than applying one contrast adjustment to the entire image.

    Guidance:
        Useful when illumination or image contrast varies across the
        field of view. It can also amplify background texture or noise.
        Compare processed images to ensure that particle patterns remain
        identifiable.

clahesize
    Description:
        Tile size used by the CLAHE preprocessing step.

    Current setting:
        clahesize = 64;

    Meaning:
        Controls the local image region over which contrast adjustment
        is performed. The precise interpretation is determined by the
        PIVlab preprocessing implementation.

    Guidance:
        This parameter is relevant when clahe is enabled. Changing it
        changes the spatial scale of local contrast enhancement.

highp
    Description:
        Enables or disables high-pass filtering of the images.

    Current setting:
        highp = 0;

    Meaning:
        High-pass filtering emphasizes smaller-scale image features,
        including particle images, while suppressing slowly varying
        background illumination.

    Guidance:
        The supplied script disables this option. It may be useful when
        uneven illumination or background gradients make particle
        patterns difficult to identify. Check that it does not amplify
        image noise.

highpsize
    Description:
        Characteristic filter size used by the high-pass preprocessing
        option.

    Current setting:
        highpsize = 15;

    Guidance:
        This setting is relevant when highp is enabled. The exact filter
        behavior and size convention are determined by PIVlab.

intenscap
    Description:
        Enables or disables intensity capping during preprocessing.

    Current setting:
        intenscap = 0;

    Guidance:
        This option is passed directly to PIVlab preprocessing. It is
        disabled in the supplied script. Consult the PIVlab version used
        with this repository for the exact intensity-capping behavior.

wienerwurst
    Description:
        Enables or disables the Wiener-filter preprocessing option.

    Current setting:
        wienerwurst = 0;

    Meaning:
        Wiener filtering is a local noise-reduction/filtering method.
        It can be used to reduce image noise while retaining useful
        particle-image information.

    Guidance:
        The supplied script disables this option. Test its effect on
        representative image pairs before using it for a full dataset.

wienerwurstsize
    Description:
        Window/size parameter supplied to the Wiener-filter option.

    Current setting:
        wienerwurstsize = 3;

    Guidance:
        Relevant only when wienerwurst is enabled. The exact filter
        neighborhood convention is determined by PIVlab.

minintens and maxintens
    Description:
        Lower and upper intensity limits passed to PIVlab preprocessing.

    Current settings:
        minintens = 0.0;
        maxintens = 1.0;

    Meaning:
        Define the intensity range supplied to the preprocessing
        routine. The images are converted to double precision before
        preprocessing, for which image intensities are typically
        represented on a 0-to-1 scale.

    Guidance:
        The supplied values retain the full normalized intensity range.
        Change these only when there is a specific image-intensity
        problem to address.


PIV CORRELATION SETTINGS

step
    Description:
        Distance, in pixels, between neighboring interrogation-window
        evaluation locations.

    Current implementation:
        step = interrogationarea / 2;

    Meaning:
        Determines the spacing of the PIV vector grid. A smaller step
        produces more closely spaced vectors and greater overlap between
        neighboring interrogation windows.

    Effect of changing the value:
        - Smaller step: denser vector field and more spatially overlapping
          windows, but more computation and correlated neighboring
          measurements.
        - Larger step: fewer vectors and less overlap, but a coarser
          spatial representation.

    Guidance:
        The current implementation uses 50% overlap for the first pass
        because step is half of interrogationarea.

subpixfinder
    Description:
        Selects the sub-pixel peak-finding method used to estimate
        particle-pattern displacement from the correlation peak.

    Current setting:
        subpixfinder = 1;

    Meaning:
        PIV correlation peaks are initially located on a discrete pixel
        grid. Sub-pixel estimation refines the peak location to estimate
        displacement at a fraction of a pixel.

    Guidance:
        This is an algorithm selection value passed to PIVlab. The
        numerical option meanings depend on the PIVlab version. Check
        the PIVlab documentation/source before changing the value.

passes
    Description:
        Number of PIV interrogation passes.

    Current setting:
        passes = 2;

    Meaning:
        Multi-pass PIV uses successive correlation passes to refine the
        displacement estimate. Later passes can use smaller interrogation
        windows and displacement information from earlier passes.

    Guidance:
        The supplied workflow uses two passes. If changing passes,
        ensure that the corresponding interrogation-area settings
        (int2, int3, int4) are consistent with the selected number of
        passes and the PIVlab implementation.

int2, int3, int4
    Description:
        Interrogation-window sizes for later PIV passes, in pixels.

    Current implementation:
        int2 = interrogationarea / 2;
        int3 = interrogationarea / 4;
        int4 = interrogationarea / 4;

    Meaning:
        These values define the interrogation-area sizes supplied to
        the multi-pass PIV routine. Smaller later-pass windows can
        improve spatial resolution after the displacement field has
        been estimated in earlier passes.

    Important:
        The supplied script sets passes = 2. Therefore int3 and int4
        may not be used by the current two-pass calculation. Their
        values are retained in the function call, but their practical
        effect depends on how the installed PIVlab version handles
        unused pass settings.

    Guidance:
        If changing the number of passes, review the PIVlab
        implementation and set each active pass size deliberately.

imdeform
    Description:
        Selects the image-deformation/interrogation-window deformation
        method for multi-pass PIV.

    Current setting:
        imdeform = '*linear';

    Meaning:
        Supplies the deformation method to the PIVlab correlation
        routine. Image deformation accounts for the estimated local
        displacement when refining later-pass correlations.

    Guidance:
        This is a PIVlab-specific option. Keep the supplied setting
        unless there is a reason to test another supported method.

repeat
    Description:
        Controls the PIVlab repeat-correlation option.

    Current setting:
        repeat = 0;

    Guidance:
        The exact behavior is controlled by the installed PIVlab
        version. It is disabled in the supplied workflow.

mask_auto
    Description:
        Controls PIVlab's automatic masking option.

    Current setting:
        mask_auto = 0;

    Guidance:
        The workflow supplies mask_inpt directly. Automatic masking is
        disabled in the supplied settings.

do_linear_correlation
    Description:
        Enables or disables the linear-correlation option.

    Current setting:
        do_linear_correlation = 0;

    Guidance:
        This is passed directly to PIVlab. Its exact algorithmic effect
        should be checked against the PIVlab version used.

repeat_last_pass
    Description:
        Controls whether the last PIV pass is repeated.

    Current setting:
        repeat_last_pass = 0;

    Guidance:
        Disabled in the supplied workflow. The exact repeat behavior
        depends on PIVlab.

delta_diff_min
    Description:
        Minimum displacement-difference threshold used by the PIVlab
        multi-pass procedure.

    Current setting:
        delta_diff_min = 0.025;

    Guidance:
        This is a PIVlab algorithm parameter, not a physical flow
        threshold. Its exact role and units/normalization should be
        confirmed in the PIVlab source for the installed version before
        changing it.

limit_peak_search_area
    Description:
        Controls whether PIVlab limits the correlation-peak search area.

    Current setting:
        limit_peak_search_area = 1;

    Guidance:
        Enabled in the supplied workflow. The exact search-area behavior
        is PIVlab-version dependent.


POST-PROCESSING AND VECTOR VALIDATION

calxy
    Description:
        Spatial calibration converted to meters per pixel.

    Implementation:
        calxy = calxy * 0.001;

    Meaning:
        Converts the main-script calibration from mm/pixel to m/pixel.

calu and calv
    Description:
        Conversion factors used to convert measured pixel displacement
        into velocity in meters per second.

    Implementation:
        calu = calxy / dt;
        calv = calxy / dt;

    Meaning:
        The PIV displacement is calibrated using meters per pixel and
        divided by the time between frames. The same conversion is used
        for both image-coordinate velocity components in this code.

valid_vel
    Description:
        Range of velocity values supplied to PIVlab post-processing.

    Current setting:
        valid_vel = [-50; 50; -50; 50];

    Meaning:
        Defines the accepted velocity bounds for the two velocity
        components in the format expected by PIVlab. The supplied
        limits are broad and are intended to reject extreme/unphysical
        vectors rather than impose a narrow expected flow range.

    Guidance:
        Check the PIVlab post-processing convention for the order of
        the four entries. The values are passed to PIVlab after
        calibration, so they should be interpreted in the units
        expected by that routine.

do_stdev_check
    Description:
        Enables or disables the standard-deviation-based outlier check.

    Current setting:
        do_stdev_check = 1;

    Meaning:
        When enabled, the post-processing routine checks vectors for
        deviations from the surrounding/statistical field.

stdthresh
    Description:
        Threshold used by the standard-deviation vector check.

    Current setting:
        stdthresh = 7;

    Meaning:
        Controls the threshold for identifying outlier vectors in the
        standard-deviation check. The exact calculation is implemented
        in PIVlab.

    Guidance:
        A lower threshold is generally more aggressive about identifying
        outliers; a higher threshold is generally more permissive. Verify
        this behavior against the installed PIVlab version.

do_local_median
    Description:
        Enables or disables the local-median validation check.

    Current setting:
        do_local_median = 1;

    Meaning:
        Checks vectors against the local neighborhood to identify
        values that differ substantially from nearby vectors.

neigh_thresh
    Description:
        Threshold used by the local-median validation check.

    Current setting:
        neigh_thresh = 3;

    Meaning:
        Controls how different a vector can be from its local
        neighborhood before it is flagged. The exact metric and
        threshold convention are defined by PIVlab.

paint_nan
    Description:
        Controls whether invalid/NaN velocity vectors are filled using
        PIVlab's inpainting function.

    Current setting:
        paint_nan = 1;

    Meaning:
        When enabled, the code calls misc.inpaint_nans on the filtered
        velocity components. This estimates values in missing regions
        from surrounding valid data.

    Important:
        The code subsequently restores NaNs at locations where the
        original PIV typevector indicates a masked region. Inpainting
        therefore fills missing invalid vectors but keeps the original
        masked-object region excluded.

    Guidance:
        Inpainting is useful for producing continuous fields for
        visualization or derivative calculations, but filled values
        are estimates rather than direct PIV measurements. Keep this
        distinction in mind when interpreting results.


DERIVED FLOW QUANTITIES
-----------------------

After PIV processing and vector post-processing, the function calculates
additional quantities for each frame pair:

    Velocity magnitude:
        sqrt(u^2 + v^2)

    Vector angle:
        atan2(v, u)

    Vorticity:
        Calculated using MATLAB's curl function. The stored result is
        assigned as -curlz in the supplied code.

    Shear rate:
        Calculated using PIVlab's plot.shear function.

    Strain-rate magnitude:
        Calculated using PIVlab's plot.strain function.

    Divergence:
        Calculated using MATLAB's divergence function.

The code also stores coordinates, original and filtered velocity
components, smoothed components, type vectors, correlation maps, and
the derived fields in the results structure.


MASKING FUNCTIONS
-----------------

create_mask.m (automatic mask)
    Inputs:
        video_file   - full path to the video
        ROI          - [x, y, width, height] rectangle in pixels
        calibration  - spatial calibration in mm/pixel
        bucket_diam  - cylinder diameter in meters
        num_cylinders- number of cylinders to mask

    Process:
        1. Reads the first video frame.
        2. Converts RGB images to grayscale.
        3. Adjusts image contrast.
        4. Applies the rectangular ROI.
        5. Smooths the image using imgaussfilt with a fixed value of 3.
        6. Uses imfindcircles to detect dark circular objects.
        7. Builds masks for the requested number of detected circles.
        8. Removes small mask regions and fills holes.
        9. Displays the detected circles and final mask.

    Automatic circle-detection settings:
        The lower and upper radius limits are calculated from
        bucket_diam and calibration, with a +/- 50 pixel range around
        the estimated radius. ObjectPolarity is set to 'dark'.

    Important:
        The function uses the first num_cylinders detected circles.
        Confirm the detections visually, especially if other dark
        circular features appear in the image. The supplied function
        signature includes calibration and bucket_diam; both are used
        to estimate the expected cylinder radius.

create_mask_by_draw.m (manual mask)
    Inputs:
        video_file   - full path to the video
        ROI          - [x, y, width, height] rectangle in pixels
        calibration  - included in the function signature but not used
                       in the supplied implementation
        bucket_diam  - included in the function signature but not used
                       in the supplied implementation
        num_cylinders- included in the function signature but not used
                       to limit the number of drawn masks

    Process:
        1. Reads the first video frame and converts it to grayscale.
        2. Adjusts image contrast.
        3. Displays only the selected ROI.
        4. Allows the user to draw circular masks using drawcircle.
        5. Repeats until the user chooses not to add another circle.
        6. Combines the drawn circles into one logical mask.

    Guidance:
        Use manual masking when automatic circle detection is unreliable
        or when the object geometry is not adequately represented by
        automatic circle detection.


OUTPUTS
-------

For each successfully processed video, the main script saves:

    <video_base_name>_PIVlab.mat

The file contains a results structure saved using MATLAB's -struct
option. Important fields include:

    x, y
        PIV grid coordinates in meters.

    u_original, v_original
        Velocity components saved from the original PIV output after
        calibration to physical units in the supplied code.

    u_filtered, v_filtered
        Velocity components after PIVlab vector post-processing.

    u_smoothed, v_smoothed
        Velocity components used by the supplied plotting routines.
        Check the unit-conversion issue described above before using
        these fields quantitatively.

    u_component, v_component
        Raw PIV velocity components before the post-processing
        conversion, as stored by the supplied code.

    typevector_original, typevector_filtered
        PIVlab vector classification/type information before and after
        filtering.

    correlation_map
        Correlation information returned by the PIV calculation.

    vorticity
        Vorticity field calculated by the processing function.

    shear_rate, strain_rate, divergence
        Derived flow quantities.

    velocity_magnitude, vectorangle
        Velocity magnitude and vector direction.

    calu, calv, calxy
        Calibration/conversion factors used during processing.

    information
        Processing metadata, including interrogation area,
        calibration, dt, and processing date.

The exact dimensions of these arrays depend on the image size, ROI,
interrogation settings, and PIVlab grid generation.

PLOTTING OUTPUTS
----------------

The plotting functions save figures into the same folder as the source
video. Depending on the selected geometry, the supplied functions
generate some or all of the following:

    One-cylinder case:
        *_u_v_quiver.png
        *_vorticity_time_ave.png
        *_streamlines.png

    Two-cylinder case:
        *_u_vel.fig
        *_vorticity_time_ave.png
        *_streamlines.png

    No-cylinder case:
        *_time_ave_vel_profile.fig
        *_vel_u_time_ave.fig
        *_vel_u_time_ave.png
        *_vort_time_ave.fig
        *_vort_time_ave.png

Some plotting functions save MATLAB .fig files as well as PNG images.
The .fig format can be reopened and edited in MATLAB.


TROUBLESHOOTING AND PRACTICAL NOTES
-----------------------------------

1. Video not found
   Confirm that the folder path is correct and that the video is an
   AVI or MOV file. The script constructs each video path from the
   folder and filename.

2. PIVlab functions not recognized
   Confirm that project_root points to the directory containing PIVlab.
   The PIVlab source and its subfolders must be on the MATLAB path.

3. Masking function not recognized
   The supplied main script calls create_mask_emma, but that function
   was not included in the uploaded folder. Change the call to the
   intended available function or add the missing function.

4. Incorrect cylinder mask
   Inspect the mask displayed by the masking function. For automatic
   masking, check the circle detections and radius range. For manual
   masking, ensure the drawn mask covers the solid object.

5. Existing results are not updated
   Set matfile_exist = 0 to rerun the PIV calculation. With
   matfile_exist = 1, the script loads the existing .mat file instead
   of recalculating the velocity fields.

6. Unexpected velocity magnitudes or derived quantities
   Check calibration and dt first. Also review the possible repeated
   unit conversion in the derived-quantity section of
   run_PIV_analysis.m.

7. Plotting or interpolation errors
   Check that the selected geometry agrees with num_cylinders, that
   the expected NaN mask/object regions exist, and that the data arrays
   contain the expected dimensions.

8. Batch processing continues after a video error
   The main script wraps each video's processing in a try/catch block.
   If an error occurs, it prints a message for that video and continues
   to the next one. The supplied catch block does not print the full
   MATLAB error report, so inspect the function call or temporarily
   display the caught exception when debugging.


PARAMETERS THAT SHOULD BE CHECKED BEFORE EVERY EXPERIMENT
---------------------------------------------------------

At a minimum, verify these values for each new experimental dataset:

    folders             Correct video folder(s)
    calibration         Correct mm/pixel calibration
    dt                  Correct time between frames (s)
    interrogationarea   Appropriate interrogation window (pixels)
    ROI                 Correct image region [x, y, width, height]
    MASK                Correct object mask
    bucket_diam         Correct cylinder diameter (m)
    num_cylinders       Correct geometry selection
    matfile_exist       0 to recalculate; 1 to reuse saved results

The internal PIVlab preprocessing, correlation, and post-processing
settings should also be reviewed when changing image quality,
particle density, camera settings, or expected flow displacement.

This README describes the behavior visible in the supplied MATLAB files.
For PIVlab-specific option codes and algorithm details, consult the
documentation/source corresponding to the exact PIVlab version installed.
