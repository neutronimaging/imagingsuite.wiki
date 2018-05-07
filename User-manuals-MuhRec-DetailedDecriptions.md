# Detailed module descriptions
## Processing modules
The processing module play a central roll in the reconstruction. They are used to manipulated the projection data prior to the back projection task. In the following sections each module is described. The order of the modules can be arbitrarily configured. In some cases it makes sense to maintain a certain order among the modules. This reordering can be done in the GUI by dragging the modules in the pre-processing module list. Unfortunately, there is a bug in the GUI package that may cause the application to crash. The reordering can also be made in the config file since the modules are executed in the order they are entered.

The modules can be configured by clicking on a module in the module list. Then, a list of parameters for the module is shown. Click on the parameter value you want to change and enter the new value. Don't forget to press enter to confirm the new entry. A module can also be temporarily disabled by unchecking the active check-box. Then it remains in the configuration but does not contribute to the processing chain. This option is useful if you want to speed up the processing a little. It can also be used to demonstrate effect before and after adding the module.

### FullLogNorm
In most cases a complete projection data set also contains open beam and dark current images. The location and names of the images are entered separately under the 'Projections'-tab. Here, you can also set the number of available reference images. The full normalization operation is computed using
<img src="http://latex.codecogs.com/svg.latex?1+sin(x)" border="0"/>
\begin{equation}
p=-\log\left(\frac{D_0}{D}\cdot\frac{I-I_{DC}}{I_{OB}-I_{DC}}\right)
\end{equation}
This equation includes correction for variations in the neutron dose.

This module computes the flat field correction of the projections. The correction is followed by the negative logarithm. The module uses the reference images entered in the projection information tab.
\begin{description}
 \item[uselut] Selects if the computation should be supported by a LUT to gain some speed. \\Values:true/false.\\Default: false (it does not bring anything)
\item[usenormregion] Selects if the norm region should be used for dose correction. \\Values:true/false.\\Default: true
\end{description}
\begin{figure}[ht!]
\centering
\includegraphics[scale=0.5]{figures3/Module_LogNorm.png}
\caption{Configuration dialog for the log norm module.}
\end{figure}
Object file: libStdPreprocModules.so

### SpotClean2
Spots are the most frequent outlier artifacts encountered in neutron imaging. These appear as line artifacts in the reconstructed data. There is a large benefit in using the spot-cleaning algorithm since this increases the signal to noise ratio in the matrix significantly.

Line artifact cleaning is parameterized by two parameters; the threshold level and a fuzziness parameter around the threshold. Mostly, the fuzzy width parameter is set to about 10\% of the threshold.
\begin{figure}[ht!]
\centering
\begin{tabular}{cc}
\includegraphics[width=0.4\textwidth]{figures/lineartifact_raw.png}&
\includegraphics[width=0.4\textwidth]{figures/lineartifact_clean.png}\\
Original & Cleaned
\end{tabular}
\caption{The effect of spot cleaning.}\label{fig_spotcleaning}
\end{figure}

The spot cleaning is parameterized by two parameters; the threshold and the mixing fuzziness. The threshold defines the intensity of the pixels to correct.
All pixels with values exceeding the threshold will be corrected. The second parameter is used for interpolation between the estimated correction values and the original image.
\[
p_{corrected}=(1-w)\,p_{original}+w\,p_{estimate}
\]
the weight function is a sigmoid centered about the threshold level. This means that some pixels below the threshold will also be involved in the correction.

The spot cleaning configuration wizard helps you to find the correct levels of the two parameters. A threshold function plot in the cumulative histogram shows in which interval the correction will work. When you execute the correction the
detection map and the the corrected image will be shown. The amount of corrected pixels will also be displayed. This wizard will only show you the region of interest you marked in the projection geometry setting. Therefore, you may want
to increase the number of slices a while for a better overview during the tuning process of the spot cleaning.
\begin{description}
 \item[gamma] This is a threshold value setting an allowed variance maximum that discriminates local image variations from actual outliers. \\
Typical value: 0.03
 \item[iterations] This is currently an unused parameter that would iterate the cleaning procedure N times.\\
Typical value: 1
 \item[maxlevel] Data clamping parameter, values greater than this level are set to the defined level.\\ Default value: 12
 \item[minlevel]Data clamping parameter, values less than this level are set to the defined level.\\ Typical value: 0
 \item[sigma] A width parameter to allow smooth mixing of the values around the threshold. \\ Default value: 0.005
\end{description}
\begin{figure}[ht!]
\centering
\includegraphics[scale=0.5]{figures/ConfSpotClean2.png}
\caption{The spot clean 2 configuration dialog.}
\end{figure}

Object file: libStdPreprocModules.so

### MorphSpotClean
Morph spot clean uses a gray scale morphological algorithm to find spots. It has the characteristic that also low intensity and wide spots can be corrected. I mostly run this module after normalization but it can also be used on the raw data.
This is a snap shot of an algorithm under development that already performs well. It is rather slow, so it not recommended to use it during geometry tuning. 
\begin{description}
\item[cleanmethod] There are different ways to replace the outliers. The default morphcleanreplace replaces with the value from a smoothed projection. 
\item[connectivity] The morphological processing operates on pixel neighborhoods. The default value is conn4.
\item[threshold] The threshold is used to discriminate the outliers from real image data. In the dialog a cumulative histogram helps you to find a suitable threshold 0.006
\item[detectionmethod] You can select to clean positive, negative, or both types of outliers. Negative (holes) are mostly caused by outliers in the projections while positive (peaks) origniate in the reference data.
\item[edgesmooth] An initialization parameter for the edge processing. It can be left at the default value 5
\item[maxarea] Regions with more pixels than this value will be rejected from the spot list. Default value 30.
\item[maxlevel] Data clamping for gray levels greater than this value. Default value is 12
\item[minlevel]-0.1
\item[sigma]0.01
\item[threading] This is a experimental switch to activate multithreaded processing. Currently , this a slower processing than single threaded. Default value: false
\end{description}
\begin{figure}
\includegraphics[width=\textwidth]{figures3/Dialog_MorphSpotClean.png}
\caption{The configuration dialog for MorphSpotClean}
\end{figure}

### ProjectionFilterSingle
This is a central module for the filtered back-projection algorithm. It applies a ramp filter combined with a apodization window line-wise on the projection data.
\begin{description}
 \item[cutoff] The cut-off frequency can be used to improve the signal to noise ratio of the reconstruction. As it has a low-pass effect it will smooth the edges in the image. It can take values between 0 and 0.5. \\Default value: 0.5
 \item[filtertype] This parameter controls the shape of the apodization filter. There are several window shapes implemented: ramlak, shepplogan, hanning, hamming, and butterworth. \\Default value: hamming
 \item[order] This parameter is only relevant for the Butterworth filter where it defines the exponent of the filter and thus controls the filter shape. \\ Default value: 0
 \item[usebias] The ramp filter cancels the DC term of the spectrum. The effect is a bias in the reconstruction. By activating this parameter a small value is added to the DC component.\\Default value: true
\end{description}
\begin{figure}[ht!]
\centering
\includegraphics[scale=0.5]{figures3/Module_ProjectionFilter.png}
\caption{The projection filter configuration dialog.}
\end{figure}
Object file: libStdPreprocModules.so

### ISSfilter
This is an experimental module used to smooth the projection data. The module uses an inverse scale space filter \cite{burger2006} to filter the individual projections. It seems to improve the SNR with maintained edge sharpness. The filter has some problems with the numerical stability, at least it is difficult to tune. There will be a tuning wizard in the future.
\begin{description}
 \item[N] Number of solution iterations. \\ Default value 10
 \item[alpha]0.25
 \item[lambda]1
 \item[tau]0.02
\end{description}
\begin{figure}[ht!]
\centering
\includegraphics[scale=0.5]{figures/ConfISS.png}
\caption{The projection filter configuration dialog.}
\end{figure}
Object file: libStdPreprocModules.so

### AdaptiveFilter
[This filter is still under development] Samples with high aspect ratio between width and thickness have an orientation dependent signal to noise ratio\cite{kachelriess2001_filter}. This filter adaptively applies more smoothing to regions with low transmission.
\begin{figure}[ht!]
\centering
\begin{tabular}{ccc}
\includegraphics[angle=90, width=0.3\textwidth]{figures/adaptive_raw.png} &
\includegraphics[angle=90, width=0.3\textwidth]{figures/adaptive_filtered.png} &
\includegraphics[angle=90, width=0.3\textwidth]{figures/adaptive_diff.png} \\
(a) & (b) & (c)
\end{tabular}
\caption{The effect of the module for adaptive filtering. The unfiltered image (a), reconstruction with the adaptive filter activated (b), and (c) is difference image between the images (a) and (b).}
\end{figure}
\begin{description}
 \item[lambda] Threshold at with the smoothing takes place. The value of lambda makes sense in the interval [0.0, 1.0]. \\Default value: 0.1
  \item[sigma] Defines the width of the mixing interval. This value should mostly be less than 0.1. \\Default value: 0.05
 \item[size] Width of the smoothing filter kernel. \\Default value: 5
\end{description}
Object file: libStdPreprocModules.so



### DataScaler
The data scaler makes a linear scaling of the data $k\,x+m$. This can be useful if have preprocessed images that are save in a 16-bit data format.

Object file: libStdPreprocModules.so
\begin{description}
 \item[offset] The offset ($m$) of the straight line. \\Default value: 0.0
 \item[slope] The slope ($k$) of the straight line. \\Default value: 1.0
\end{description}

### GeneralFilter
This module provides a convolution filter. 
Object file: libStdPreprocModules.so
\begin{description}
 \item[size]3
 \item[type]box (the only supported)
\end{description}

### PolynomialCorrection
This module applies a polynomial to each pixel value. This is used to correct for beam hardening effects in the reconstructed image.
Object file: libStdPreprocModules.so
\begin{description}
 \item[Coefficents] The coefficients of the terms of the polynomial starting with $a_0$ i.e. there must be PolynomialDegree+1 values.\\ Default value: 0.0 1.0
 \item[PolynomialDegree] Sets the polynomial degree, the module can handle up to the 8th degree. \\Default value: 1
\end{description}
\begin{figure}[ht!]
\centering
\includegraphics[scale=0.5]{figures3/ConfPolyCorr.png}
\caption{The projection filter configuration dialog.}
\end{figure}

### BasicRingClean
The basic ring clean subtracts a high-pass filtered average sinogram from all sinogram. This a rather crude way of ring correction but it will cancel some of the rings.\\
Object file: libStdPreprocModules.so

### MedianMixRingClean
Ring artifacts are with line artifacts the most common artifact in a CT slice. This is a basic method for correcting ring artifacts. It identifies outliers in the average sinogram and corrects them by the local median.
\begin{description}
 \item[threshold] Sets a threshold on the local variance that identifies an outlier that would cause a ring. \\ Default value: 0.01
\item[width] Sets a smooth weighting interval for the replacement. Typically this value is about 10\% of the threshold. \\ Default value: 0.001
\end{description}
\begin{figure}[ht!]
\centering
\includegraphics[scale=0.5]{figures/ConfMedMixRing.png}
\caption{The median mix ring clean configuration dialog.}
\end{figure}

Object file: libStdPreprocModules.so

### WaveletRingClean
This ring cleaning module works in the sinogram domain. It does the cleaning using a combination of wavelet and fourier transforms\cite{muench2009_stripefilter}. My experience is that shorter wavelets produce better results and mostly three or less levels. Typical effects of over filtering are wide ripples (rings). If you have very wide rings it cn be beneficial to increase the number of levels. 

\noindent Object file: libStdPreprocModules.so
\begin{description}
 \item[decnum] Number of decomposition levels. \\Default value: 5
 \item[sigma] Width of the Gaussian that forms the stop band. \\ Default value 0.1
 \item[wname]The name of the wavelet base. \\Default value: daub25
\end{description}
\begin{figure}[ht!]
\centering
\includegraphics[width=0.75\textwidth]{figures3/WaveletRingCleanDlg.png}
\caption{Dialog to tune the ring correction using wavelet ringclean. Left panel is original, mid shows the processed sinogram, and the panel to the right shows the difference.}
\end{figure}

### SpotRingClean
[There are better choices...] Ring cleaning by spot cleaning is an experimental module that is not finished. It cleans some of the rings but the performance is still not satisfying.

Object file: libStdPreprocModules.so
\begin{description}
 \item[gamma] Threshold level in the detection image. \\Default value: 0.01
 \item[iterations] Number of times the filter should be repeated. \\Default value: 1
 \item[sigma] Width of the mixing interval. \\ Default value: 0.001
\end{description}

### TranslatedProjectionWeighting
This module weights the projections near the center of rotation to provide a smooth stitching of the projection data when you reconstruct data that is acquired with the center near the edge. This is a method to increase the FOV at maintained resolution. We usually don't use this method since it requires twice as many projection for a good result. 

Object file: libStdPreprocModules.so
\begin{description}
 \item[weightfunction] sigmoid
 \item[width] 5
\end{description}

### CountNANs
This module is mainly for debugging use. It counts the number of pixels set to NaN. This can be helpful to identify which module causes the numeric errors in your processing chain.

Object file: libInspectorModules.so

### ProjectionInspector
This module is not fully implemented but is intended to open a display window that shows the projections in their current condition. It generally not recommended to use this module since it is very time consuming to show the data.

Object file: libInspectorModules.so

### SaveProjections
This module save the projection data in the current state of processing as a set of 32-bit tif images.

Object file: libInspectorModules.so
\begin{description}
\item[path] Path to the destination folder 
\item[filemask] File mask of the written files. It shall always contain a block of \verb+#+'s as placeholder for the file index. Default value:\verb+./projections_####.tif+
\item[imagetype] Selects the file type of the projection data. It can be either projections or sinograms. \\Default value: projections.
\item[filetype] Selects the precision of the data in the written files. It can be 8- or 16- bit unsigned or 32 bit floating point.\\Default value: 32bit floating point.
\end{description}
\begin{figure}[ht!]
\centering
\includegraphics[width=0.5\textwidth]{figures/SaveProjectionsDlg.png}
\caption{Dialog to set the values of the SaveProjections module.}
\end{figure}