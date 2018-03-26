# The Viewer
The viewer area on the right hand side of the application main window is used to display projections and reconstructed slices. If move mouse pointer to the viewer and wait shortly a tool tip message will appear. It tells you the position and intensity on position you point with the mouse. This is useful to determine threshold levels guiding algorithms like the margin detector.

The contrast and brightness can be adjusted by dragging using the right mouse button. If you pause while the right mouse button is pressed, a tool tip shows the current brightness and contrast.

A level dialog appear if you press "l' when the viewer is active. You can also mark regions in the viewer and press the Get ROI button related to the viewer.  

You can also obtain region statistics and histogram from a ROI if you press i, see fig \ref{fig_infodlg}.
\begin{figure}
\centering
\includegraphics[width=0.6\textwidth]{figures3/Viewer_InfoDialog.png}
\caption{The local information dialog of the viewer.}\label{fig_infodlg}
\end{figure}
I have started to implement zoom (+ and -) and pan (press p). To return from the pan mode press r. This is still under development and the ROIs do not appear as expected.
