To gain a richer understanding of which visual primitives CNNs use to automate diagnosis, we passed images from the Digital Database for Screening Mammography (DDSM) through two diﬀerent models and recorded their discrimination performance. We then evaluated the visual primitives that emerged for each model using [Network Dissection](http://netdissect.csail.mit.edu/), a novel unit visualization technique.

### Dataset

In order to ascertain alignment of image labels with both image-wide observations and local events, we used images from the [Digital Database for Screening Mammography](http://marathon.csee.usf.edu/Mammography/DDSM/), a dataset constructed to facilitate research in computer-aided breast cancer screening. DDSM consists of 2,500 studies, each including two images of each breast, patient age, ACR breast density rating, subtlety rating for abnormalities, ACR keyword description of abnormalities, and information about the imaging modality and resolution. Labels include image-wide designations (e.g., cancerous, benign, and normal) and pixel-wise segmentations of lesions.

### System Architectures


![Figure 1: AlexNet trained on a completely diﬀerent dataset of Places365 for scene recognition, applied to the whole mammogram image.](https://writelatex.s3.amazonaws.com/nywgqjvzscmc/uploads/1559/14687894/1.png) Figure 1: AlexNet trained on a completely diﬀerent dataset of Places365 for scene recognition, applied to the whole mammogram image.

![](https://writelatex.s3.amazonaws.com/nywgqjvzscmc/uploads/1554/14687883/1.png) Figure 2: GoogleNet ﬁne-tuned with local labels on patches of an image. Image is dissected in multiple patches (overlapping with a sliding window) and then passed through a copy of a CNN with the local label determined by the lesion masks from DDSM. After ﬁnetuning GoogleNet we tested performance on the task of classifying whether the patch contains a malignant lesion. Performance on out-of-sample prediction was as follows: Area Under Curve (AUC) 0.8627, Area Under Precision-Recall Curve: 0.325. We could correctly detect 68% of positive patch examples (radiologist’s positive detection rate ranges between 0.745 and 0.9235,6), by incorrectly predicting as positive 2% of the negative examples.

### Network Dissection

Network Dissection is a novel method for assessing how well a visual concept is disentangled within CNNs. Disentanglement is a measure of how clear a visual concept is in terms of human perception. Thus, Network Dissection deﬁnes and quantiﬁes intepretability as a measure of how well network visualizations align with sets of human-interpretable concepts. The process of applying Network Dissection to a CNN is inspired by the methodology used in neuroscience to investigate analogous problems in the human brain. To evaluate our networks using Network Dissection, we ﬁrst collected a diverse set of human-interpretable concepts used by radiologists to diagnose breast abnormalities. We then passed test images from DDSM forward through our CNNs and recorded which receptive ﬁelds caused strong activations in which units in order to quantify their alignment. In this manner, we can visualize the visual primitives associated with each unit in the network by looking at which ROIs from the test set activated each unit.

![](https://writelatex.s3.amazonaws.com/nywgqjvzscmc/uploads/501/14684019/1.jpg) 
Figure 3: Several calciﬁcation detectors emerge in layer conv5 of the AlexNet.







