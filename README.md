# Language Detector
A simple neural network which can predict the language of an input. The notebook contains the model and the last cell contains the method to predict a language from an input.

## Requirements:
1. The file was originally made using Python 3.12.7
2. The packages used are pandas, scikit-learn and torch

## How to run:
1. First run all the cells
2. The last cell can be used to predict the language of an input

## Approach
The model consists of a neural network with an embedding layer followed by three linear layers. To predict languages it looks at individual characters to find correlations inside languages.