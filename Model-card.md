# Model Card for Brain Tumor Classification

## Model Details

Model Name: Brain Tumor Classifier V1.0<br>
Model Framework: PyTorch<br>
Model Architecture: VGG16<br>
Training Algorithm: Stochastic Gradient Descent (SGD) with a learning rate scheduler<br>

## Intended Use

This model is intended to classify brain tumor types using histopathological data. It is designed to be used in a research context or to assist medical professionals in diagnosing brain tumors. The model is not intended to replace professional medical advice.
Factors

The model was trained on the Digital Brain Tumour Atlas dataset, which contains information about a variety of tumor types. The dataset is histopathological, so the model is dependent on the quality of these images and their accurate classification. The model was trained to distinguish between 127 different tumor types.

## Metrics

Model performance was assessed using multiple metrics: loss (using Cross-Entropy Loss), accuracy, precision, recall, and F1 score. These metrics were computed on both a validation dataset and the training dataset itself to monitor and prevent overfitting.

![](https://dsm04pap003files.storage.live.com/y4mXzIjVJHYAw-wQzfgrN6ubRl5V6Uts_edW3HYLZEgysJkJXY0sZ4eTdrsRsCB66FS3sCpOOppJmxA0fqDPRO3e8W0i49u9IvMNgyX3MvMcT5N_3mYz8aMX_Z3BsrK7BwHUOw3kzJTE0_idP0-1Ro1Hn4eQARcKeIOPMmik_OXsYAWPSea2sdynfTU_YLzNWioG6kJDwiTsKOV2Ob8EYfsuA?encodeFailures=1&width=1590&height=593)

![](https://dsm04pap003files.storage.live.com/y4mmytCgkaKoWpdwCIH-8Z5sWk45HiHzlZ1h22b-zWuDKKYNH9yiV9cTJh5PhY0ICEKL6yZBGvt4PQ3OZVjKiu7pYj7U3YvO2Bfrhmh_ym4y04Btq7MDwbrfI-VovKPb9htxRlBd4ctrbhn_TkYlYsp5Tb1wks9rgwrRmE6KrjQD-2nMvSsLKhW9z-MbnZxhYk5EVdUa0SMi6wCbwVdssAh1A?encodeFailures=1&width=1189&height=789)

## Evaluation Data

The model was evaluated using a hold-out validation set derived from the same Digital Brain Tumour Atlas dataset. This evaluation set was not used during model training to ensure an unbiased estimation of the model's generalization ability.

## Training Data

The model was trained on the Digital Brain Tumour Atlas dataset. The dataset was divided into a training set and a validation set. The training process lasted for 300 epochs, with the learning rate decreasing by a factor of 1/e every 25 epochs using a predefined scheduler.

## Ethical Considerations

This model should only be used to assist in brain tumor classification and should not be relied upon as the sole diagnostic tool. The model may not perform with the same level of accuracy across all demographics due to biases inherent in the training dataset. Professional medical consultation and imaging tests should always be prioritized.

## Caveats and Recommendations

The model has shown signs of overfitting during training and requires further improvements and more diverse data to enhance its generalization ability. The performance may be affected by the overfitting, and caution should be exercised when interpreting the results.
The effectiveness of the model can be influenced by the quality and resolution of input images. It may not perform well on low-resolution or noisy images that differ significantly from the histopathological images it was trained on. Users should ensure the images they provide for classification are clear and of high quality for the best results.