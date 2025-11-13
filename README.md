# EENG-427-Neural-Networks-final-project
Reimplementation of DeepSIG using a transformer

We implemented DeepSIG as proposed in [1] but we replaced the LSTM path with a transformer network

Timeline
11-17-25 - Implement ResNet18 Discreet Wavelet Transform path plus FC network. Train and test on RML2016.10.a [2] and [3]
11-21-25 - Implement LSTM path plus FC connecting it to the above network. train and test as above
11-24-25 - Implement graph path plus FC. Train as above
12-01-25 - Replace LSTM path with Transformer network, train as above. Compare results and write up report

[1] K. Qiu, S. Zheng, L. Zhang, C. Lou and X. Yang, "DeepSIG: A Hybrid Heterogeneous Deep Learning Framework for Radio Signal Classification," in IEEE Transactions on Wireless Communications, vol. 23, no. 1, pp. 775-788, Jan. 2024, doi: 10.1109/TWC.2023.3281896. keywords: {Modulation;Feature extraction;Convolutional neural networks;Deep learning;Discrete wavelet transforms;Classification algorithms;Computational modeling;Modulation classification;deep learning;sequence;image;graph}, 

[2] T. J. O’Shea, J. Corgan, and T. C. Clancy, “Convolutional radio modula-
tion recognition networks,” in Proc. Int. Conf. Eng. Appl. Neural Netw.
Cham, Switzerland: Springer, Aug. 2016, pp. 213–226.

[3] https://panoradio-sdr.de/radio-signal-classification-dataset/
