# Processing files and file names before reconstructing
MuhRec offers a tool to rename and combine sets of files. This is useful when you have
1. Interrupted scans, where the restarted scan has a new location and restarted file indexing. 
2. Scans with repeated takes on the same position and you want to merge all repeats into single files. 
3. Reordering golden ratio scans into a sequence scan.

You reach the file conversion tool from the __File__ menu

<img width="436" height="277" alt="Screenshot 2025-11-13 at 09 28 59" src="https://github.com/user-attachments/assets/e2111016-bee4-49ec-ad77-c2a6af8d0454" />

## Combining multiple subscans

1. Use the '+' button to add image data sets
<img width="975" height="951" alt="Screenshot 2025-11-13 at 09 31 59" src="https://github.com/user-attachments/assets/f5663f99-45ef-4396-b460-c0e6ccced6ac" />

The following dialogue appears
<img width="512" height="288" alt="Screenshot 2025-11-13 at 09 30 54" src="https://github.com/user-attachments/assets/f7188382-097b-43b9-bde0-7c3d39b28611" />

2. Selected data sets appear in the data sets list. You can drag and drop the data set to rearrange them if you need to order them differently.

3. Set the Output information. 
4. Press __Start conversion__ to rename the data sets into the specified location.

## Reducing repeated takes into single images
1. Select at least one data set like in the sub-scan case. 
2. Activate the Combine images
<img width="274" height="148" alt="Screenshot 2025-11-13 at 10 18 17" src="https://github.com/user-attachments/assets/70731a85-68bd-4cd3-9197-8cf60e219dfa" />

3. Select how many images to combine using the step field. The dialog will tell how well the step size matches the number of available images. The rest should be zero for a perfect match.
4. Select combination method
    - Sum - Sums the images
    - Average - Computes the average of the images. This is outlier sensitive.
    - Median - Computes the median of the selection. Suppresses outliers but is statistically incorrect, the SNR is lower than with an average.
    - Weighted Average - Computes a weighted average based on the local variance. Suppresses outliers and approaches the true average.
    - Min - Computes the minimum among the selected images
    - Max - Computes the maximum among the selected images
5. Set the output information (destination path, file mask, and first index)
6. Click the __Start conversion__ button.

## Rearranging a golden ratio scan
1. Select at least one data set like in the sub-scan case.
2. Use the combo box for scan order to select golden ratio

<img width="536" height="38" alt="Screenshot 2025-11-13 at 10 54 52" src="https://github.com/user-attachments/assets/6fcb1888-7a80-4bdd-a4f7-7d38ea1e246a" />

3. Select scan length 180 or 360 degrees 
4. Set the file index of the first projection in the golden scan.
5. Set the output information (destination path, file mask, and first index)
6. Click the __Start conversion__ button.