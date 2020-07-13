# CTEM - Common Terrain in Emulated Mars

**Introduction**

The CTEM is a semantic segmentation dataset comprises of images captured using a wheeled mobile robot (WMR) in an emulated martian test yard. The dataset provides 2402 images (540x960) and ground-truth masks for 6 classes.

![CTEM sample images](https://github.com/WMR-team/CTEM/tree/master/samples/CTEM_sample_images.png)

**Instructions**

The data is available for download on XX.

On extraction, the downloaded file results in the following directory

```
CTEM/
	JPEGImages/
		1994 RGB images.
	SegmentationClass/
		1994 ground-truth segmentation masks.
	Visualizations/
		1994 RGB ground-truth segmentation. visualizations.
	ImageSets/
		Training and validation spilts for data.
	TestSet/
		JPEGImages/
			408 RGB images.
		SegmentationClass/
			408 ground-truth segmentation masks.
		Visualizations/
			408 RGB ground-truth segmentation.
		ImageSets/
			Testing spilts for data.
```

**Image naming rules**

The images in the JPEGImages are named as follows:  XXXX_XXXX_(fall/spring)_partial(optional).jpg

e.g. 0001_0002_fall.jpg

Meaning: The 2nd image of the 1st rount collected in the fall with fully annotation.

e.g. 0013_0011_spring_partial.jpg

Meaning: The 11st image of the 13st route collected in the spring with partial annotation.

**Reference**

If you use CTEM in your research, please cite the following:

```

```

**Acknowledgements**

We acknowledge the efforts of WMR-team in the collection and manual annotation of the dataset.

**Questions and Comments**

For comments and feedback, contact Ruyi Zhou at zhouryhit@gmail.com