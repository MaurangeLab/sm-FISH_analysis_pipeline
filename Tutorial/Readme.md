# Analysis tutorial

## Analysis
In this section, you will be able to try the pipeline with a stack that we tested previously.

First, follow the steps in the "installation" part of the introduction readme.

To start trying the pipeline, go to https://drive.google.com/drive/folders/1ba1tU4iCUwcuiVIrBzaxO-MjkPu-qOHU?usp=sharing and get the "Miranda2" cellpose model, and one of the two spots segmentation models : linknet-vgg16-sigmoid-0.h5 (Epyseg model) or the "New" folder which is a Spotiflow model. Given that the two of these are equivalent in terms of accuracy, I would suggest using the Spotiflow model as it is taking a couple minutes compared to 20min for the Epyseg model. Drag and drop the Miranda and spot segmentation models in the right panels of the Models section in the parameters. Then, get the test stack, "test_stack.tif" and drag and drop it in the files to analyze section. This stack is crop of a confocal image of a drosophila larvae brain lobe. 

Follow the steps in the "How to use it ?" part of the introduction readme, knowing that the channels are organized as follows :
- The first channel ("0") is the DAPI. Cannot be segmented by Miranda model, you still can run a protein of interest analysis.
- The second channel ("1") is the Miranda one. Miranda is a protein that marks the neuroblasts and the Miranda model is made to segment it.
- The third channel ("2") is the probe one. Here I used an intronic probe so the spots are at most 2 per neuroblasts.
- The fourth and last channel ("3") is the Asense one. Asense is marking only the neuroblasts of Type I and not Type II, so you can use it as a cell type marker to distinguish the two, and then run normalisation using the Type I as a reference.

## Results 

Now, you might want to see the results of the analysis. To do so, you can use the Viewer and the data explorer, which are really intuitive.

First, drag and drop the resulting analysis folder in the Viewer. There you can judge the results by looking across the stack and clicking cells. You can also change any information in the results : delete a cell, invalidate/validate spots, change types (that are aberrant since it is a crop). Then compile your changes.

Now that you've corrected the results, you can drag and drop the folder in the data explorer. There, you can explore and understand the results of the analysis. Use the filters to see only one type of cells, or one range of spot number, spot intensities or else. Select a column below the tab and use the proportions button to see how the data is distributed in that column with your filters on. Use copy column or copy means by sample to transfer the data to prism or other statistical analysis software

You are now fully able to use the pipeline correctly !


