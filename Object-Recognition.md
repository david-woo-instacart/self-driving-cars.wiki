## Goal:
* Document best practices and considerations
* Link out to specific code examples
* Save others time and share learnings

## Steps to create a object recognition model
### 1.Data Processing
  * Exploration. Check what classes are being presented and distribution. Think about impact on generalization of model. Choices here are whether to balance the sample set. Model will be biased towards picking the more frequently occurring sign and whether this is ok
  * Cleaning. Are images of high quality? Check Brightness/Intensity/Contrast of images. This can be done manually by taking a sample of images. However, there are probably ways to plot histograms of this Dark images or images that are too bright may need to have their contracts normalized. Use [Contrast Limit Histograms](https://github.com/david-woo-instacart/self-driving-cars/blob/master/traffic-classifier/pyimagesearch/data/data_processor.py#L98) to equalize images. 
  * Normalization. In deep neural networks, there are independencies on weights on different layers, each increase or decrease in weights in sensitive to what it represents. Normalize values to help the model train better, each update in weights is consistent across the network. _**Current state of the art**_: Histogram normalization techniques seems to be [dominant](http://www.wseas.us/e-library/conferences/2009/cambridge/ISPRA/ISPRA24.pdf) technique
  * Augmentation. Affine transformation ( rotation, crop, blue, translate) [Code](https://github.com/david-woo-instacart/self-driving-cars/blob/master/traffic-classifier/pyimagesearch/data/data_processor.py#L56) Keras also has functions but may only have a fixed list of transformations available
### 2.Model Architecture
  * Bootstrap. Find baseline models and use this as a starting point
  * Underfitting: 
       * Data is king. Explore data. See which classes model performs poorly on for clues
       * Add more data by augmenting data.
       * More layers help. Especially CNN layers. 
       * Increase number of filters and increase filter sizeIn general
       * Compare models at a smaller epoch. so far found 5 epochs is enough to see if models will outperform each 
other
       * Learning rate optimizer - use adaptive. this can speed up learning as well as prevent from choosing too high of learning rate
  * Overfitting:
       * Maxpooling for CNN layers. Use max pooling in between successive layers of CNN. this helps down sample
       * Use dropout in between dense layers ( drop out of 0.5)
  * In general, 
       * selecting model architecture was key in getting a good model. 
       * need a good modeling framework to test different model architectures quickly to make improvements

### 3.Model Evaluation
       * Analyzing classes where model did well and did poorly can help give clues on how to improve the model
       * Tools are : i) plotting images and classes predicted ii) confusion matrix

### 4. Modeling pipeline
       * Forming a good modeling pipeline is actually high leverage to improve models
       * Some hacks i) can continue epochs from last iteration ii) random search to find optimal architectures iii) use others models as a baseline and search from there iv) explore and plot dataset to give intuition on what data processing techniques are important