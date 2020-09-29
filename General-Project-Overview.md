# Overall objectives

- be able to compute random match probabilities for prints with certain features, using data collected from the local population

- understand the variability in shoe class characteristics over variables like time, location, weather, and population

- (2nd stage) compare class characteristics across populations/locations

# Shoe Features

_class characteristics_ are features which are shared by e.g. all shoes of the same model - things like type of shoe, tread patterns, shoe material, etc.

_subclass characteristics_ are features which are shared by several shoes, but not all shoes of the same size/model. These characteristics might be defects in specific machines that leave damage to the shoe sole, for instance.

_individual characteristics_ are features which are unique to the specific shoe. Randomly acquired characteristics (RACs) are a subset of these individual characteristics which arise due to damage and wear. RACs can be used to identify a specific print made by a specific shoe. 

Some characteristics, such as wear patterns, have elements of both class and individual features (that is, it is not yet completely certain whether wear patterns can be individualized). 

This project is concerned with class characteristics. Specifically, we're interested in tread patterns and features. 

<details><summary>
References</summary>

- Bodziak, W. J. (2000). Footwear Impression Evidence: Detection, Recovery, and Examination. CRC Press.
- Champod, C., Voisard, R., & Girod, A. (2000). A statistical study of air bubbles on athletic shoesoles. Forensic Science International, 109(2), 105–123.
- Gross, S., Jeppesen, D., & Neumann, C. (2013). The variability and significance of class characteristics in footwear impressions. Journal of Forensic Identification, 63(3), 332.
- Hamm, E. D. (1989). The individuality of class characteristics in Converse All-Star footwear. Journal of Forensic Identification, 39(5), 277–292.
- Hancock, S., Morgan-Smith, R., & Buckleton, J. (2012). The interpretation of shoeprint comparison class correspondences. Science and Justice, 52(4), 243–248.
- Jay, C., & Grubb, M. (1985). Defects in Polyurethane-soled Athletic Shoes—Their Importance to the Shoeprint Examiner. Journal of the Forensic Science Society, 25(3), 233–238.
- Kaye, D. H. (2012). LIKELIHOODISM, BAYESIANISM, AND A PAIR OF SHOES. Jurimetrics, 53(1), 1–9. JSTOR.
- Koehler, J. J. (2011). If the Shoe Fits They Might Acquit: The Value of Forensic Science Testimony. Journal of Empirical Legal Studies, 8(s1), 21–48. https://doi.org/10.1111/j.1740-1461.2011.01225.x
- Music, D. K., & Bodziak, W. J. (1988). Evaluation of the air bubbles present in polyurethane shoe outsoles as applicable in footwear impression comparisons. Journal of Forensic Science, 33(5), 1185–1197.
- Petraco, N. D., Gambino, C., Kubic, T. A., Olivio, D., & Petraco, N. (2010). Statistical discrimination of footwear: A method for the comparison of accidentals on shoe outsoles inspired by facial recognition techniques. Journal of Forensic Sciences, 55(1), 34–41.
- R. J. Davis. (1981). An Intelligence Approach to Footwear Marks and Toolmarks. Journal of the Forensic Science Society, 21(3), 183–193.
- Scientific Working Group for Shoeprint and Tire Tread Evidence. (2013). Range of Conclusions Standard for Footwear and Tire Impression Examinations (No. 10). https://www.nist.gov/sites/default/files/documents/2016/10/26/swgtread_10_range_of_conclusions_standard_for_footwear_and_tire_impression_examinations_201303.pdf
- Vernon, W., Parry, A., & Potter, M. (1999). Moving Towards Consensus: The First Draft of an Evaluative Instrumental Grid to Interpret Shoe Wear Patterns. Journal of Forensic Identification, 42(2), 142–173.
- Wilson, H. D. (2012). Comparison of the individual characteristics in the outsoles of thirty-nine pairs of Adidas Supernova Classic shoes. Journal of Forensic Identification, 62(3), 194.
</details>



## Class Characteristic Classification

Tread features are usually determined by examiners using broad geometric descriptors, at least wheen examiners are doing the initial classification. There are many different algorithms which do not use human-understandable features for shoe encoding; these algorithms have not gained much traction because examiners don't necessarily trust how they work. 

> Any solution we come up with has to be explainable to forensic examiners, who are often math-shy.

<details><summary>Examiners have proposed several different schemes to classify or catalog features on shoes and/or to use class characteristics to differentiate shoes</summary> 

- Gross, S., Jeppesen, D., & Neumann, C. (2013). The variability and significance of class characteristics in footwear impressions. Journal of Forensic Identification, 63(3), 332.
- Benedict, I., Corke, E., Morgan-Smith, R., Maynard, P., Curran, J. M., Buckleton, J., & Roux, C. (2014). Geographical variation of shoeprint comparison class correspondences. Science and Justice, 54(5), 335–337.
- Facey, O., Hannah, I., & Rosen, D. (1992). Shoe wear patterns and pressure distribution under feet and shoes, determined by image analysis. Journal of the Forensic Science Society, 32(1), 15–25.
- Hamm, E. D. (1989). The individuality of class characteristics in Converse All-Star footwear. Journal of Forensic Identification, 39(5), 277–292.
- Parent, Sandy. (n.d.). Significance of Class association of Shoe Prints. https://www.slideserve.com/ayasha/significance-of-class-association-of-shoe-prints
- Wahdan, T., Abandah, G. A., Seyam, A., Awwad, A., & Shdaifat, I. (n.d.). Tire Type Recognition Through Treads Pattern Recognition and Dot Code OCR.
- Wilson, H. D. (2012). Comparison of the individual characteristics in the outsoles of thirty-nine pairs of Adidas Supernova Classic shoes. Journal of Forensic Identification, 62(3), 194.
</details>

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

<details><summary>
This particular partition isn't great - circles aren't distinguishable from text, for instance, polygons aren't easily separable from quads, and there are intermediate shapes that aren't quite one thing or another. </summary>


![Classes get confusing](images/labelme-imgs/dc_circle_quad_confusion.png)

![Not everything is labeled correctly](images/labelme-imgs/adidas_circle_pred_correct.png)


![unscaled heatmap - DC](images/heatmaps/heatmap-quad-4-dc-pure-se-navy_product_7270757_color_9.png)

![unscaled heatmap - adidas](images/heatmaps/heatmap-test_image.png)

![unscaled heatmapp - seychelles](images/heatmaps/heatmap-text-2-seychelles-slow-down-blush-metallic_product_9017725_color_34700.png)
</details>

Any basis we use should be (at least ideally) something that the model can predict accurately. So we should operationally define what the characteristics mean in a way that is able to accommodate most geometric objects which are part of common brand patterns (e.g. DC shoes, adidas). Ideally, we'd also have features that are mutually exclusive, but that may or may not work out. 


### Approaches to Class Characteristic Identification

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
    
    
Additional tools that may be useful:

- contrast correction (basic image processing)

- edge detection (basic image processing)

- remove color and other auxiliary features that don't show up in footprints

- profiling shoe types based solely on the outline around the shoe?



***

There are lots of approaches to shoe matching that hinge on non-human-interpretable features. The challenge is in having the computer identify features in a way that a human might label them. Even with training data, that gets tricky. 

<details><summary>
Various automated approaches/references </summary>

- Alexander, A., Bouridane, A., & Crookes, D. (1999). Automatic classification and recognition of shoeprints. Image Processing And Its Applications, 1999. Seventh International Conference on (Conf. Publ. No. 465), 2, 638–641 vol.2. https://doi.org/10.1049/cp:19990401
- AlGarni, G., & Hamiane, M. (2008). A novel technique for automatic shoeprint image retrieval. Forensic Science International, 181(1–3), 10–14. https://doi.org/10.1016/j.forsciint.2008.07.004
- Cervelli, F., Dardi, F., & Carrato, S. (n.d.). A Translational And Rotational Invariant Descriptor For Automatic Footwear Retrieval Of Real Cases Shoe Marks. 1665–1669.
- Chazal, P. de, Flynn, J., & Reilly, R. B. (2005). Automated processing of shoeprint images based on the Fourier transform for use in forensic science. IEEE Transactions on Pattern Analysis and Machine Intelligence, 27(3), 341–350. https://doi.org/10.1109/TPAMI.2005.48
- Kong, B., Supancic, J., Ramanan, D., & Fowlkes, C. (2017). Cross-Domain Forensic Shoeprint Matching. British Machine Vision Conference, 17.
- Kong, B., Supancic, J., Ramanan, D., & Fowlkes, C. C. (2019). Cross-Domain Image Matching with Deep Feature Maps. International Journal of Computer Vision. https://doi.org/10.1007/s11263-018-01143-3
- Kortylewski, A. (n.d.). Model-based Image Analysis for Forensic Shoe Print Recognition. 124.
- Lai, M.-Y., & Wang, L.-L. (2008). Automatic shoe-pattern boundary extraction by image-processing techniques. Robotics and Computer-Integrated Manufacturing, 24(2), 217–227. https://doi.org/10.1016/j.rcim.2006.10.005
- Luostarinen, T., & Lehmussola, A. (2014). Measuring the Accuracy of Automatic Shoeprint Recognition Methods. Journal of Forensic Sciences, 59(6), 1627–1634. https://doi.org/10.1111/1556-4029.12474
- Pavlou, M., & Allinson, N. M. (2006). Automatic extraction and classification of footwear patterns. International Conference on Intelligent Data Engineering and Automated Learning, 721–728.
- Rathinavel, S., & Arumugam, S. (2011). Full Shoe Print Recognition based on Pass Band DCT and Partial Shoe Print Identification using Overlapped Block Method for Degraded Images. International Journal of Computer Applications, 26(8), 16–21. https://doi.org/10.5120/3126-4301
- Xiao, R., & Shi, P. (2008). Computerized Matching of Shoeprints Based on Sole Pattern. In S. N. Srihari & K. Franke (Eds.), Computational Forensics (Vol. 5158, pp. 96–104). Springer Berlin Heidelberg. https://doi.org/10.1007/978-3-540-85303-9_9
- Zhang, L., & Allinson, N. (2005). Automatic shoeprint retrieval system for use in forensic investigations. UK Workshop On Computational Intelligence, 99.
- Zhang, Y., Fu, H., Dellandréa, E., & Chen, L. (2017). Adapting Convolutional Neural Networks on the Shoeprint Retrieval for Forensic Use. In J. Zhou, Y. Wang, Z. Sun, Y. Xu, L. Shen, J. Feng, S. Shan, Y. Qiao, Z. Guo, & S. Yu (Eds.), Biometric Recognition (pp. 520–527). Springer International Publishing.
</details>

# Challenges in Shoe Research

1. No database of all shoes    
Shoes are released by thousands of different companies, in many different countries. Even brands that have existed for a long time change the tread patterns of their models occasionally (Converse may be an exception here). So a tread pattern from a shoe made in 2009 may be very diffeerent from the same model released in 2010; it may also be different between two shoes of the same model but different sizes released at the same time.

2. No way to see which shoes are actually worn in the population
    - Even if you could monitor all of the shoes purchased in a local area, people buy shoes online or leave the area, buy shoes, and then bring them back. There is no easy way to track which shoes are purchased... and even if you could do that, it still wouldn't tell you which shoes are commonly worn. So it's incredibly hard to get the denominator in a random match probability, because it is hard to assess which shoes are worn or owned by the general public.

    - The shoes worn in a population are likely to be different based on geography, even in a hyper-local area. The shoes people wear around the capitol building in Lincoln are likely very different than those worn on campus (even the shoes worn on City campus are likely different than those on East campus). So this is a hyper-local spatial problem.

3. Identifying shoe brands is difficult    
Because of (1), it is hard to take a print (or even a shoe in some cases) and determine what the make/model of the shoe might be. What we can do, however, is to go off of the design elements and determine a set of similar shoes - shoes which have similar design elements and thus might be associated with similar prints. This isn't definitive, but it does at least provide some information. 

4. Collecting this data has been historically very labor intensive - researchers go to a public place (parks, the DMV) and ask nicely to collect prints from everyone present. Then they catalog the class characteristics of each print manually. To get multiple locations, times, etc. is extremely costly. 

What if we could automate that process? Collect the data using a scanner (e.g. like license plate readers on highways) and then automatically "read" the shoe print for class characteristics? If we could do that, we could probably get enough data to make progress on the statistical issues. 

# Engineering and Scanner Design

Main Engineering concerns - 

- destruction proof

- weather resistant - temperature, ground movement, etc.

- privacy protection (extremely out of focus past 6" from surface)

- nonslip surface

- image quality

- ideally, picture of shoe sole and side of the shoe simultaneously.

<details><summary>Initial prototype</summary>
![Prototype scanner](images/prototype/20190328_152218.jpg)

![Prototype scanner](images/prototype/20190328_152239.jpg)

![Shoe image from the prototype scanner](images/prototype/GOPR1231-blur-enhance.JPG)

</details>

<details><summary>What shoes actually look like under the different materials which may be used</summary>

Glass

![Glass, actual scanner](images/prototype/actual_shoe_scanner_img1_glass.jpg)
![Glass, actual scanner](images/prototype/actual_shoe_scanner_img2_glass.jpg)


Thick acrylic

![Thick acrylic, actual scanner](images/prototype/actual_shoe_scanner_img1_thick_acrylic.jpg)
![Thick acrylic, actual scanner](images/prototype/actual_shoe_scanner_img2_thick_acrylic.jpg)

These are worst-case-scenario pictures - uncontrolled lighting/glare, scuffs, etc.

![This is a more recent picture - not sure what's going on here, but it's at least more promising quality-wise](images/prototype/shoe_scanner_july2020.jpg)
</details>


# General project dynamics/skills

This project requires an interesting set of skills/abilities:

- combine thinking about how you perceive something with algorithm design

- think in both practical terms and in algorithms

- communication with practitioners, engineers, and statisticians is important

- thinking in (modular) pipeline form: step 1, step 2, etc., so that certain modules can be swapped in or out as necessary

- strong programming skills in R or python (ideally both)


Traits I look for in students:

- out of the box ideas to hard problems

- resilience

- good communication

- being able to ask for help when you need it

- writing documentation + code

- focus on reproducibility and maintainability of code/software

These are very high-level objectives that I try to work towards myself, but I've also noticed that students I work successfully with tend to have most of these traits in some form or another.
