Table of contents
* [Introduction](https://github.com/neutronimaging/imagingsuite/wiki/User-manuals-MuhRec-Introduction)
* [A First Reconstruction](https://github.com/neutronimaging/imagingsuite/wiki/User-manuals-MuhRec-FirstRecon)
* [Detailed module descriptions](https://github.com/neutronimaging/imagingsuite/wiki/User-manuals-MuhRec-DetailedDecriptions)
* [The Viewer](https://github.com/neutronimaging/imagingsuite/wiki/User-manuals-MuhRec-Viewer)
* [Projection data](https://github.com/neutronimaging/imagingsuite/wiki/User-manuals-MuhRec-ProjectionData)
* [Tilt correction](https://github.com/neutronimaging/imagingsuite/wiki/User-manuals-MuhRec-Tilt)
* [Spatio-temporal tomography](https://github.com/neutronimaging/imagingsuite/wiki/User-manuals-MuhRec-SpatioTemporal)
* [Reconstruction from command line](https://github.com/neutronimaging/imagingsuite/wiki/User-manuals-MuhRec-CLI)


 





# Continued development
MuhRec is continuously developing to adapt to new challenges at the neutron imaging beamlines at Paul Scherrer Institut. Unfortunately, it is not only new development but also bug fixing. To fix bug the input from users is important, so I kindly ask you to report problems when the software misbehaves.

For the continued development it also important with feedback regarding improvements of existing and new features. So, if you have any comments that you would like to share I appreciate if you send them to me. I cannot promise that I will implement everything but I will at least consider it.


* If you use the results in a publication. The following publication should
cited: Anders P. Kaestner, \emph{MuhRec -- A new tomography reconstructor},
Nuclear Instruments and Methods in Physics Research Section A:
Accelerators, Spectrometers, Detectors and Associated Equipment
Volume 651, Issue 1, 21 September 2011, Pages 156-160,
doi:10.1016/j.nima.2011.01.129

# Parameter file format
The parameter file is formatted with xml and is divided into subsections.
Here the default parameter file is shown:

    <reconstructor>
    <userinformation>
        <operator>Anders Kaestner</operator>
        <instrument>ICON</instrument>
        <projectnumber>P11048</projectnumber>
        <sample>Curse tablet</sample>
        <comment>No comment</comment>
    </userinformation>
    <system>
        <memory>6000</memory>
        <loglevel>message</loglevel>
    </system>
    <projections>
        <dims>2048 2048</dims>
        <resolution>0.0135 0.0135</resolution>
        <firstindex>1</firstindex>
        <lastindex>625</lastindex>
        <projectionstep>1</projectionstep>
        <repeatline>false</repeatline>
        <scantype>sequential</scantype>
        <imagetype>projections</imagetype>
        <center>568</center>
        <translation>false</translation>
        <tiltangle>0</tiltangle>
        <tiltpivot>0</tiltpivot>
        <correcttilt>false</correcttilt>
        <filemask>tablet_####.fits</filemask>
        <path>/home/data/P11048_tablet/tomo/</path>
        <referencepath>/home/data/P11048_tablet/tomo/</referencepath>
        <obfilemask>ob_####.fits</obfilemask>
        <obfirstindex>1</obfirstindex>
        <obcount>5</obcount>
        <dcfilemask>dc_####.fits</dcfilemask>
        <dcfirstindex>1</dcfirstindex>
        <dccount>5</dccount>
        <roi>600 400 1700 432</roi>
        <doseroi>300 600 350 800</doseroi>
        <scanarc>0 360</scanarc>
    </projections>

    <matrix>
        <dims>1100 1100 32</dims>
        <rotation>0</rotation>
        <serialize>false</serialize>
        <path>/home/kaestner/work/svn/</path>
        <matrixname>tablet_####.tif</matrixname>
        <filetype>TIFF16bits</filetype>
        <firstindex>0</firstindex>
        <grayinterval>-1 0.728486</grayinterval>
    </matrix>

    <processchain>
        <preprocessing>
            <module>
                <modulename>FullLogNorm</modulename>
                <sharedobject>libStdPreprocModules.so</sharedobject>
                <active>true</active>
                <parameters>
                    <uselut>false</uselut>
                    <usenormregion>true</usenormregion>
                </parameters>
            </module>
            <module>
                <modulename>SpotClean2</modulename>
                <sharedobject>libStdPreprocModules.so</sharedobject>
                <active>true</active>
                <parameters>
                    <gamma>0.03</gamma>
                    <iterations>1</iterations>
                    <maxlevel>12</maxlevel>
                    <minlevel>0.0</minlevel>
                    <sigma>0.005</sigma>
                </parameters>
            </module>
            <module>
                <modulename>MedianMixRingClean</modulename>
                <sharedobject>libStdPreprocModules.so</sharedobject>
                <active>true</active>
                <parameters>
                    <threshold>0.01</threshold>
                    <width>0.001</width>
                </parameters>
            </module>
            <module>
                <modulename>ProjectionFilterSingle</modulename>
                <sharedobject>libStdPreprocModules.so</sharedobject>
                <active>true</active>
                <parameters>
                    <cutoff>0.5</cutoff>
                    <filtertype>hamming</filtertype>
                    <order>0</order>
                    <usebias>true</usebias>
                </parameters>
            </module>
        </preprocessing>

        <backprojector>
            <module>
                <modulename>MultiProjBP</modulename>
                <sharedobject>libStdBackProjectors.so</sharedobject>
                <active>true</active>
                <parameters>
                    <ProjectionBufferSize>16</ProjectionBufferSize>
                    <SliceBlock>64</SliceBlock>
                    <SubVolume>1</SubVolume>
                </parameters>
            </module>
        </backprojector>

    </processchain>

   </reconstructor> 
Most of the parameters can be set with GUI. There are however some exceptions.

* \verb+<memory>+ amount of memory available for reconstruction, unit mb.
* \verb+<projectionbuffersize>+ number of projections to process simultaneously.
* \verb+<sliceblock>+ max number of slices to process in one processing block.

The buffer parameters have direct impact on the reconstruction time.

# Intended new features
1. Flip, and 90$^{\circ}$ rotations.
2. True rotation of the projections.
3. Center estimation by reconstruction.
4. Add a module for QNI for the projections. QNI is a method to reduce the impact of scattering on the data. It often makes it possible to quantify the water content in a sample.
5. Your suggestions.

# Known bugs and limitations
## Limitations

* Center of rotation can not be found for translated projection data.

## Known bugs

* The reconstructor may crash when the number of slices is not a factor of 4. 
* The translated center reconstruction does not reconstruct correctly near the center of rotation.
This is especially noticeable when tilt correction is activated
* Muhrec may crash, if you use the projection slider too much or rapidly.
* The module selection list in add module is not cleared when a new object file is opened.
* Zooming and panning in the viewer is incomplete.
