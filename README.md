# Design-Thinking-Project
Deep Learning based Audio Language Model which understands speech and non speech together.To understand speech random forest is used to identify emotion by converting speech to text.Non speech is understood by deep learning algorithm CNN(Convolutional Neural Network) with the help of spectrogram representation.

1)alm.ipynb consists of both emotion model(random forest) and environment detection model(Convolutional Neural Network).
2)app.py consists of loading to models and allowing user to upload audio and give combined analysis using streamlit interface.
3)bc_utils.py handles preprocessing,augumentatioetc to the audio files,4)utils.py makes audio suitable for keras data generator
