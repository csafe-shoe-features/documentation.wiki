# Input data

- Photo of shoe sole (from scanner)

- Photo of shoe side (from scanner)

- GPS info (from scanner location)

- Date/time info (from scanner computer)

    - Use to get weather information (w/ GPS)
    
    - May combine with e.g. Google trends for traffic around that location? local calendar? 
    
Once the data is collected, the next step is to build an automatic image processing pipeline that takes the images and derives meaningful human-recognizable features.

# Image Processing pipeline

For any of the image processing work to happen, we need to utilize students to label images (class characteristics, brands, etc.) to serve as training data. We may also have to do some manual image editing using e.g. Gimp (free photoshop clone) to get a sense for what operations are most useful.


0. Privacy protection
    - IRB requires manual determination of whether identifying information is present (tattoos, etc.)
    - May eventually be able to train a neural network?

1. Clean up images
    - contrast leveling
    - glare reduction
    - figure/background separation

2. Feature extraction using neural networks    
It is likely that this step will require several different neural network models trained using different training data

    - geometric shapes/bounding boxes/location
    - brand/logos
    - type of shoe (boot, flip flop, sandal, sneaker, dress shoe, high heel)
    - size information (objective size relative to the surface, not shoe size)
    - wear patterns (later in the project)
    
Issue | photo | photo | photo | photo
----- | ----- | ----- | ----- | -----
The same model may come in many different colors | ![](images/same-model/adidas-gamecourt-footwear-white-shock-cyan-matte-silver_product_9152357_color_788789.jpg)  | ![](images/same-model/adidas-gamecourt-light-granite-footwear-white-grey-three-f17_product_9152357_color_788803.jpg)  | ![](images/same-model/adidas-gamecourt-multicourt-collegiate-navy-footwear-white-hi-res-yellow_product_9152340_color_787413.jpg)  | ![](images/same-model/adidas-gamecourt-multicourt-footwear-white-footwear-white-shock-red_product_9152356_color_784656.jpg)
The same model comes in different sizes with diff features | ![](images/same-model/converse-chuck-taylor-all-star-core-ox-black_product_108000_color_3.png)  | ![](images/same-model/converse-kids-chuck-taylor-all-star-2v-sparkle-ox-infant-toddler-mouse-enamel-red-white_product_9151870_color_788551.png)
It's hard to see texture on very dark/light colored shoe sole regions | ![](images/same-model/new-balance-fresh-foam-zante-v4-ice-blue-pigment_product_8990306_color_764843.jpg)

End result: Feature database
    - each "encounter" should be archived as a single row in a database
    - may use unsupervised clustering to identify relevant classes of time/date/location/weather/shoe characteristics?

# Statistical analysis

Class characteristic trends:

- Spatial
- Temporal
- Weather
- Corresponding local events (e.g. athletic games, protests, etc.)

Population effects:

- differences in footwear worn in e.g. Lincoln vs. Ames, IA
- differences in footwear worn by general population vs. by those arrested    
(Stage 2 of this project is to build an indoor scanner for use in police stations)

There is a broader statistical question: What is the correct reference population to use for computing a random match probability? Do you need to take into account the time of the crime? What about the date? How close in geographical proximity do you need to be? (We can maybe estimate that based on the amount of geographic variability, but ?)

Other issues:

- repeated capture of the same individual (nonrandom sampling/catch and release sampling)

- censoring based on machine malfunction (may be weather related)

- censoring based on weather (people are less likely to walk around in the rain in general)



# Forensic connections

Right now, examiners in the US don't use footwear much (it's very commonly used in Europe, but mostly for solving property crimes). Part of this is because of the issues with forensics in the US (see refs below), but part of it is because people aren't trained in footwear evidence and/or don't see much value in it - the infrastructure at the local and national level isn't there. 

If we can make footwear as useful as e.g. fingerprints, then we can help to ensure that people aren't easily falsely convicted on forensic evidence, but also that people are not getting away with crimes because of poor forensic methods. Adding probailistic methods in helps with achieving both goals. 



# References

- [National Research Council (U.S.), National Research Council (U.S.), & National Research Council (U.S.) (Eds.). (2009). Strengthening forensic science in the United States: A path forward. National Academies Press.](https://www.ncjrs.gov/pdffiles1/nij/grants/228091.pdf)

- [President’s Council of Advisors on Science and Technology. (2016). Forensic Science in Criminal Courts: Ensuring Scientific Validity of Feature Comparison Methods.](https://obamawhitehouse.archives.gov/sites/default/files/microsites/ostp/PCAST/pcast_forensic_science_report_final.pdf)


## Footwear

- Bodziak, W. J. (2000). Footwear Impression Evidence: Detection, Recovery, and Examination. CRC Press.

- Bodziak, W. J. (2017). Forensic Footwear Evidence: Detection, Recovery and Examination, SECOND EDITION. CRC Press.

- Davis, R. J., & DeHaan, J. D. (1977). A Survey of Men’s Footwear. Journal of the Forensic Science Society, 17(4), 271–285. https://doi.org/10.1016/S0015-7368(77)71161-2
- Geradts, Z., & Keijzer, J. (1996). The image-database REBEZO for shoeprints with developments on automatic classification of shoe outsole designs. Forensic Science International, 82(1), 21–31. https://doi.org/10.1016/0379-0738(96)01963-9
- Hamm, E. D. (1989). The individuality of class characteristics in Converse All-Star footwear. Journal of Forensic Identification, 39(5), 277–292.
- Koehler, J. J. (2011). If the Shoe Fits They Might Acquit: The Value of Forensic Science Testimony. Journal of Empirical Legal Studies, 8(s1), 21–48. https://doi.org/10.1111/j.1740-1461.2011.01225.x
- Milne, R. (2001). Operation Bigfoot – a volume crime database project. Science & Justice, 41(3), 215–217. https://doi.org/10.1016/S1355-0306(01)71895-3

- [Scientific Working Group for Shoeprint and Tire Tread Evidence. (2013). Range of Conclusions Standard for Footwear and Tire Impression Examinations (No. 10).](https://www.nist.gov/sites/default/files/documents/2016/10/26/swgtread_10_range_of_conclusions_standard_for_footwear_and_tire_impression_examinations_201303.pdf)

## Automatic feature detection in shoes

- Cervelli, F., Dardi, F., & Carrato, S. (n.d.). A Translational And Rotational Invariant Descriptor For Automatic Footwear Retrieval Of Real Cases Shoe Marks. 1665–1669.
- Geradts, Z., & Keijzer, J. (1996). The image-database REBEZO for shoeprints with developments on automatic classification of shoe outsole designs. Forensic Science International, 82(1), 21–31. https://doi.org/10.1016/0379-0738(96)01963-9
- Gueham, M., Bouridane, A., Crookes, D., & Nibouche, O. (2008). Automatic Recognition of Shoeprints using Fourier-Mellin Transform. 2008 NASA/ESA Conference on Adaptive Hardware and Systems, 487–491. https://doi.org/10.1109/AHS.2008.48
- Iwama, H., Okumura, M., Makihara, Y., & Yagi, Y. (2012). The OU-ISIR Gait Database Comprising the Large Population Dataset and Performance Evaluation of Gait Recognition. IEEE Transactions on Information Forensics and Security, 7(5), 1511–1521. https://doi.org/10.1109/TIFS.2012.2204253
- Kong, B., Supancic, J., Ramanan, D., & Fowlkes, C. (2017). Cross-Domain Forensic Shoeprint Matching. British Machine Vision Conference, 17.
- Kong, B., Supancic, J., Ramanan, D., & Fowlkes, C. C. (2019). Cross-Domain Image Matching with Deep Feature Maps. International Journal of Computer Vision. https://doi.org/10.1007/s11263-018-01143-3
- Kortylewski, A. (n.d.). Model-based Image Analysis for Forensic Shoe Print Recognition. 124.
- Lai, M.-Y., & Wang, L.-L. (2008). Automatic shoe-pattern boundary extraction by image-processing techniques. Robotics and Computer-Integrated Manufacturing, 24(2), 217–227. https://doi.org/10.1016/j.rcim.2006.10.005
- Luostarinen, T., & Lehmussola, A. (2014). Measuring the Accuracy of Automatic Shoeprint Recognition Methods. Journal of Forensic Sciences, 59(6), 1627–1634. https://doi.org/10.1111/1556-4029.12474
- Mikkonen, S., Suominen, V., & Heinonen, P. (1996). Use of footwear impressions in crime scene investigations assisted by computerised footwear collection system. Forensic Science International, 82(1), 67–79. https://doi.org/10.1016/0379-0738(96)01968-8
- Pavlou, M., & Allinson, N. M. (2006). Automatic extraction and classification of footwear patterns. International Conference on Intelligent Data Engineering and Automated Learning, 721–728.
- Rathinavel, S., & Arumugam, S. (2011). Full Shoe Print Recognition based on Pass Band DCT and Partial Shoe Print Identification using Overlapped Block Method for Degraded Images. International Journal of Computer Applications, 26(8), 16–21. https://doi.org/10.5120/3126-4301
- Xiao, R., & Shi, P. (2008). Computerized Matching of Shoeprints Based on Sole Pattern. In S. N. Srihari & K. Franke (Eds.), Computational Forensics (Vol. 5158, pp. 96–104). Springer Berlin Heidelberg. https://doi.org/10.1007/978-3-540-85303-9_9
Zhang, L., & Allinson, N. (2005). Automatic shoeprint retrieval system for use in forensic investigations. UK Workshop On Computational Intelligence, 99.
Zhang, Y., Fu, H., Dellandréa, E., & Chen, L. (2017). Adapting Convolutional Neural Networks on the Shoeprint Retrieval for Forensic Use. In J. Zhou, Y. Wang, Z. Sun, Y. Xu, L. Shen, J. Feng, S. Shan, Y. Qiao, Z. Guo, & S. Yu (Eds.), Biometric Recognition (pp. 520–527). Springer International Publishing.
