Each model is evaluated on three metrics: **usability**, **accuracy**, and **speed**. 

**Usability** is based on subjective experiences of installing and integrating the model into a workflow. Awareness of the challenges one might encounter to use a model – necessary libraries or assets, particular pipeline generation or output format – contributes to the decision of which model to use. 

**Accuracy** refers to the results of the pipeline experiments, documenting the f1-score and accuracy for testing on each dataset. The overall accuracy of a model is central to its usefulness, but the same model may have better results for specific datasets, making it valuable to test on more than one. 

Finally, **speed** represents the number of seconds needed to process each dataset. Some models require more time to process data, especially larger datasets, so it is valuable to know how much time each one requires, and whether there is an association with the model’s accuracy. 