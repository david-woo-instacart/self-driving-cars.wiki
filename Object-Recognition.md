## Goal:
* Document best practices and considerations
* Link out to specific code examples
* Save others time and share learnings

## Steps to create a object recognition model
### 1.Data Processing
  * Normalization. Why normalization is important? Link
  * Augmentation. Affine transformation ( rotation, crop, blue, translate)
  * Brightness/Intensity/Contrast. Enhance features in image by normalizing contrast
### 2.Model Architecture
  * Bootstrap. Find baseline models and use this as a starting point
  * Underfitting: 
       * Data is kind. Explore data. See which classes model performs poorly on for clues
       * Add more data by augmenting data.
       * More layers help. Especially CNN layers. 
       * Increase number of filters and increase filter sizeIn general

### 3.Model Evaluation