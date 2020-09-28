# Overall objectives

- be able to compute random match probabilities for prints with certain features, using data collected from the local population

- understand the variability in shoe class characteristics over variables like time, location, weather, and population


# Shoe Features

_class characteristics_ are features which are shared by e.g. all shoes of the same model - things like type of shoe, tread patterns, shoe material, etc.

_subclass characteristics_ are features which are shared by several shoes, but not all shoes of the same size/model. These characteristics might be defects in specific machines that leave damage to the shoe sole, for instance.

_individual characteristics_ are features which are unique to the specific shoe. Randomly acquired characteristics (RACs) are a subset of these individual characteristics which arise due to damage and wear. RACs can be used to identify a specific print made by a specific shoe. 

Some characteristics, such as wear patterns, have elements of both class and individual features (that is, it is not yet completely certain whether wear patterns can be individualized). 

This project is concerned with class characteristics. Specifically, we're interested in tread patterns and features. 



## Class Characteristic Classification

Tread features are usually determined by examiners using broad geometric descriptors, at least wheen examiners are doing the initial classification. There are many different algorithms which do not use human-understandable features for shoe encoding; these algorithms have not gained much traction because examiners don't necessarily trust how they work. 

> Any solution we come up with has to be explainable to forensic examiners, who are often math-shy.

Examiners have proposed several different schemes to classify or catalog features on shoes and/or to use class characteristics to differentiate shoes 

- Gross, S., Jeppesen, D., & Neumann, C. (2013). The variability and significance of class characteristics in footwear impressions. Journal of Forensic Identification, 63(3), 332.
- Benedict, I., Corke, E., Morgan-Smith, R., Maynard, P., Curran, J. M., Buckleton, J., & Roux, C. (2014). Geographical variation of shoeprint comparison class correspondences. Science and Justice, 54(5), 335–337.
- Facey, O., Hannah, I., & Rosen, D. (1992). Shoe wear patterns and pressure distribution under feet and shoes, determined by image analysis. Journal of the Forensic Science Society, 32(1), 15–25.

The reasons for using these features for similarity, rather than trying to use them to explicitly ID make/model of each shoe are: 

- Knockoffs have similar tread patterns to name-brand shoes
- Many shoes have similar tread patterns across brand; the specific variations may not be distinguishable under normal conditions for data collection
- Unknown shoes can still be classified and assessed

It's a constant problem to keep up with shoe patterns/models - even the most complete databases have about 50K shoes in them, and that is insufficient to handle all of the variations in tread design within models for different sizes and manufacturing batches. In addition, these databases may not handle shoes which aren't marketed in the US/Europe, knock-off brands, and specific types of footwear that may be more common in certain regions (e.g. golf shoes in Florida or heavy-duty snow boots in Alaska). 

### Example: How class characteristic identification works in practice (and why it's hard)

![Image of a shoe print](images/database_60.png)

This shoe might be said to contain:
- circles (ball of the foot)
- parallel curved lines (ball of the foot)
- a logo (arch)
- quadrilaterals (heel)
- chevrons (heel)
- X shapes (throughout) - could also be referred to as quadrilaterals

In other words, not only are there a number of different characteristics, some of these characteristics occur at different resolutions (the size of the chevrons vs. the circles) and some are even nested within other characteristics.

In addition, there is some ambiguity between how certain features are described - at the toe of the shoe it seems there are X shapes, but in the arch region it seems that there are rectangles with small tick marks bisecting each side. We have no problem accepting that something could be both things, but it is harder to train an algorithm to do this sort of discrimination.

### Class characteristic basis (prev. used)

<table class="featuretable">
<thead><tr><th style = "width:33%"> Bowtie </th><th style = "width:33%"> Chevron </th><th style = "width:33%"> Circle </th></tr></thead>
<tr><td><img src="images/class_examples/bowtie_examples.png" alt = "Bowtie examples"/></td><td><img src="images/class_examples/chevron_examples.png" alt = "Chevron examples"/></td><td><img src="images/class_examples/circle_examples.png" alt = "Circle examples"/></td></tr>
<tr><th> Line </th><th> Polygon </th><th> Quadrilateral </th></tr>
<tr><td><img src="images/class_examples/line_examples.png" alt = "Line examples"/></td><td><img src="images/class_examples/polygon_examples.png" alt = "Polygon examples"/></td><td><img src="images/class_examples/quad_examples.png" alt = "Quadrilateral examples"/></td></tr>
<tr><th> Star </th><th> Text </th><th> Triangle </th></tr>
<tr><td><img src="images/class_examples/star_examples.png" alt = "Star examples"/></td><td><img src="images/class_examples/text_examples.png" alt = "Text examples"/></td><td><img src="images/class_examples/triangle_examples.png" alt = "Triangle examples"/></td></tr>
</table>

This particular partition isn't great - circles aren't distinguishable from text, for instance, polygons aren't easily separable from quads, and there are intermediate shapes that aren't quite one thing or another. 


![Classes get confusing](images/labelme-imgs/dc_circle_quad_confusion.png)

![Not everything is labeled correctly](images/labelme-imgs/adidas_circle_pred_correct.png)


![unscaled heatmap - DC](images/heatmaps/heatmap-quad-4-dc-pure-se-navy_product_7270757_color_9.png)

![unscaled heatmap - adidas](images/heatmaps/heatmap-test_image.png)

![unscaled heatmapp - seychelles](images/heatmaps/heatmap-text-2-seychelles-slow-down-blush-metallic_product_9017725_color_34700.png)


Any basis we use should be (at least ideally) something that the model can predict accurately. So we should operationally define what the characteristics mean in a way that is able to accommodate most geometric objects which are part of common brand patterns (e.g. DC shoes, adidas). Ideally, we'd also have features that are mutually exclusive, but that may or may not work out. 


### Approach to Class Characteristic Identification

Past work:

- Convolutional Neural Networks: use a pre-trained CNN, train a new classifier to take advantage of the features it recognizes. (CoNNOR model - Convolutional neural network for outsole recognition)
    - Could only work with 256x256 px chunks
    - Shoe divided up into chunks by an outside script, each chunk was classified separately
    - We used VGG16, but there are [many other architectures](https://towardsdatascience.com/various-types-of-convolutional-neural-network-8b00c9a08a1b)

- Fast-RCNNs: use a pre-trained RCNN to propose regions of a shoe that have characteristics, then identify which characteristics are in that region.
    - Whole shoe scaled to a specific input size; individual regions proposed and identified
    - Capable of using context to merge proposal regions
    - For each feature, produces a bounding box
    
    - [Here is an explanation of the difference between different types of FR-CNNs](https://towardsdatascience.com/r-cnn-fast-r-cnn-faster-r-cnn-yolo-object-detection-algorithms-36d53571365e)
    
    - We didn't get very far with this but not because the method wasn't useful.

Other approaches not yet tried:

- Texture based segmentation
    - not all features are single instances - often, they're textures that tile a region of the shoe. If we can separate out those regions, we could use that as a feature as well.

- FCNN - fully convolutional neural networks - capable of taking an input image of any size and classifying the output on a pixel-by-pixel basis. Usually used for figure/ground separation, texture segmentation, etc.
    - [FCNNs for image segmentation](https://leonardoaraujosantos.gitbook.io/artificial-inteligence/machine_learning/deep_learning/image_segmentation)
    

***

There are lots of approaches to shoe matching that hinge on non-human-interpretable features. The challenge is in having the computer identify features in a way that a human might label them. Even with training data, that gets tricky. 



Other references for consideration: 

- Cervelli, F., Dardi, F., & Carrato, S. (n.d.). A Translational And Rotational Invariant Descriptor For Automatic Footwear Retrieval Of Real Cases Shoe Marks. 1665–1669.

- Bodziak, W. J. (1986). Manufacturing processes for athletic shoe outsoles and their significance in the examination of footwear impression evidence. Journal of Forensic Science, 31(1), 153–176.





#



