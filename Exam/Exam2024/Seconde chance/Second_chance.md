# Classification using pytorch

Questions: 
1. Generation: 
- How many events are generated ?
- Explain how are the background events generated ?
- What is the difference between the signal and background generation ?
- what is the covariant matrix doing ?
- Explain the cell where the label are defined.

2. Exploration
- What can you deduce from this plot ?
- What is the difference between the plots on the diagonal and the other ones ?
- What would you have done differently if you had to make similar plots without using seaborn ?

3. Prepare the data for pytorch
- Explain the difference between train / test / valid. Give the number of events used in each case in this exemple.
- What is the pyTorch DataLoader doing ?

4. Build models
- Explain what is a neuron. You can draw a sketch on the board.
- Show graphically how the logistic regression is build in this model.
- How many weights are involved in this model ?
- Motivate the use of the sigmoid function. What is the related formula?
- Explain how the structure given in the solution is related to your drawing. (If no drawing just explain how the class is build)
- What are the differences between the LR and the MLP ? You can make a similar drawing as for the LR
- What is the role of the activation function ? Why using ReLu ?


5. Train model
- Explain the steps of the model training: forward pass, back propagation
- What's the main difference between the training and validation step ?
- Why are we taking the average of the loss ?
- Can you tell whether we trained on signal, background or both events ? Why ?
- Comment the evolution of the loss with the number of epochs. When would you stop training the model ?


6. Test phase and results
- What is represented in the first figure ? 
- How would you change the plot to get the train output ?
- From this plot, how would you categorise an unknown event ?
- Define the False positive rate. (FP/(FP+TN)*100)
- Compute its value.
- What is plotted on the ROC curve ?
- What do you learn from it ?
- Why is the random guess shown as a diagonal line ?

7. Train model with the Neural network
- Comment the evolution of the loss with the number of epochs. When would you stop training the model ?
- Is the MLP performing better than the LR ? quote several metrics on each figure.
