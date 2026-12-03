# CNN Model
An image classification model is built using CNN.
## Dataset
The dataset used is the **Intel Image Classification** dataset available in Kaggle.
## Information
The train and test directories contain images belonging to 6 classes.
## Preprocessing
1. The size of all images is changed to 150 x 150.
2. The images are normalized.
3. Data augmentation is applied.
4. 20% of the training set is separated and used for validation.
## Training the model
A CNN model is trained on the training set and validated using the validation set. The training accuracy is 88.84% and the validation accuracy is 87.70%.
## Evaluating the model
1. The accuracy of the model on the testing set is 87.23%
2. The recall, precision and F1 score was calculated for each class.