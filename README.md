# ACT-Project
ACT Dataset and machine learning 
My project will use an F1 data set from Kaggle to answer the question, 'Can you group F1 drivers (2010-2026) into distinct performance groups using machine learning?', I chose this data set as it appeals to me personally, is easy to sort through and use, and there are a multitued of questions that can be asked and tailored to different neural or non-neural networks. 

Q1) - Non-Neural Network: Data clustering 
For Q1 I chose data clustering as it fits my question the best, is easily to visualise and see exactly whether my question works, and easily can be compared to the neural network technique to see which of the techniques is better suited for this question. I tested using a decision tree using a slightly different question, but i found them to be more difficult to read and I couldn't quite tweak it in a way that I wanted and have it be easier to understand so I went with data clustering instead. 

Q2) -Neural Network: Autoencoder
For Q1 I originally chose a Self-Organizing map, as based on this website: https://www.geeksforgeeks.org/deep-learning/types-of-neural-networks/ it seemed to be the best fit, as it was easy to visualise and could be easily compared to the non-neural network technique, due to its similiar use of data clustering. After testing this to get a heat-map matrix and a U-matrix and it just did not work, the heat map matrix was fine and showed roughly what the data clustering did, but the U-matrix I just could not get to work without straying too far from the set paramaters and how the data base is structured. So I decided to try an autoencoder, and this worked a lot better, both for visualisation and for being able to use the data set in a way that I want.

Q3) Question - How do the parameters of a convolutional (or autoencoder) network affect its performance?
I chose this question as it links directly to my neural network notebook, and it helps with explaining exactly what is happening in notebook 2 on a more advanced level. 