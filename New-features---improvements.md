# Future development notes for Playing card demo

The demo is in a working state with some basic documentation. As it was developed in a fixed length of time there are bugs, missing and incomplete features. The following are a number of the known areas that could be improved.

## Adding CUDA support to docker

The docker container does not support CUDA. If a host machine has a device that supports CUDA, this should be enabled in the Docker container to speed up computation.

## The live camera feed does not always stay in real time

If the machine the demo is running on is not powerful then the live camera feed may run in slower than real time. It might be possible to speed this up / make the live camera feed quality dynamic.

## Add remaining Flask error messages

Not all HTTP error messages have been added to the Flask app.

## The order of playing cards should be by rank, not alphabetical

The order of playing cards in the dataset is alphabetical. This has extended over to the demo. The order of playing cards should be in rank order (2, 3, 4, ..., J, Q, K, A) not 10, 2, 3 etc. To fix this issue either the dataset can be updated (this might be required for other issues) or a converter to go between the dataset card order and the desired card order.

## The walk-through struggles to correctly highlight some elements

The walk-through on the results page sometimes highlights the wrong elements or does not make the "previous" and "next" buttons visible. the JS dependency (https://github.com/votch18/webtour.js) that was used might need an update or replaced to fix these issues.

## Add a key for saliency maps

The saliency map shows input feature relevance. Red is for positive relevance and blue for negative relevance. This should be made more clear in the demo.

## Model performance with a webcam and different decks of playing cards

The model was trained on a single deck of playing cards that were all digital. The demo accepts a camera input which may mean inputs are out of distribution and thus the model does not perform well. The model should be adjusted (probably re-trained as a minimum) to improve performance with a camera. Possible changes to the dataset include adding more decks of cards, randomly placing the cards in the image, including pictures of cards and changing the size of the cards in the images.

The original dataset is available here: https://huggingface.co/datasets/JackFurby/playing-cards

## Auto card finding

A camera input could automatically adjust to find playing cards in the live feed. This might be possible to add with a YOLO network?