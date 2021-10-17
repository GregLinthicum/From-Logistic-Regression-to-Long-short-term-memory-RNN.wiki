# Introduction

The technology emerges from the state where the machine did not even get the words you were uttering and responded in a choppy robotic way to the open space of the creativity unimaginable ever before.

The time has arrived to venture into improving the attention [span](https://medium.com/inside-machine-learning/what-is-a-transformer-d07dd1fbec04#7ad6) of Amazon's Alexa, Google's Assistant, and Apple's Siri. Alexa services exploded into over seventy thousand of skills. Companies and governments use speech recognition and speech synthesis in telephony, in the browser or in in the field applications. It all got traction in 2017 when [Deep Learning](https://readwrite.com/2017/04/28/what-is-deep-learning-il1/) became irreversibly commercial.  

Now we're talking. 

The text you are reading on this Wiki page right now is just a graphical representation of the soundtrack. Let's cut out this impediment. Typing skills just like a calligraphy a century ago would become obliviated. Not so quick.  Writing provides a spectrum of services perhaps underestimated before. First, the written text allows us to synchronize on pronunciation - or communicating despite different pronunciations ( ask Chinese). Second, the written text provides an access to the treasury of historical records. At this time the written text is still a better form of data representation for conducting searches and for more advanced forms of information processing than soundtracks allow to achieve.

## Taxonomy

### Supervised Learning

* Artificial Neural networks ( ANN )
* Multilayer Perceptrons (MLPs)
* Convolutional Neural Networks (CNNs)
* Recurrent Neural Networks (RNNs)
* Long short-term memory (LSTM) 

### Unsupervised Learning

* Self-Organizing Maps (SOM)
* Restricted Boltzman Machines (RBM)
* Deep Boltzmann Machines (DBM)
* Deep Believe Networks (DBN)
* Auto-Encoders (AE)
    * Sparse Auto-Encoder (SAE)
    * Stacked Auto-Encoder (SAE)
    * Stacked Sparse Auto-Encoder (SSAE)
    * Variational Autoencoder (VAE)
* Generative Pre-trained Transformer (GPT)

## Libraries that dominate the market
* [Chainer](https://pypi.org/project/chainer/)  pip install chainer
* [MXNet](https://mxnet.apache.org/versions/1.7.0/get_started/) - Apache pip install mxnet
* [OpenCV](https://opencv.org) pip3 install opencv-python
* [PyTorch](https://pytorch.org/tutorials/) - Facebook pip install "torch-1.5.0+cpu-cp37-cp37m-win_amd64.whl"
* [scikit-learn](https://scikit-learn.org/stable/modules/classes.html)
* [Theano](https://pypi.org/project/Theano/) pip install Theano
* [TensorFlow](https://www.tensorflow.org/tutorials) - Google pip install tensorflow

[.](https://towardsdatascience.com/pytorch-vs-tensorflow-in-2020-fe237862fae1), [*](https://syncedreview.com/2019/04/23/tensorflow-pytorch-or-mxnet-a-comprehensive-evaluation-on-nlp-cv-tasks-with-titan-rtx/) [CUDA](https://pytorch.org/docs/stable/notes/cuda.html) [CUDA](https://www.nvidia.com/en-sg/data-center/gpu-accelerated-applications/tensorflow/) [CUDA](https://mxnet.apache.org/versions/1.6/api/python/docs/tutorials/getting-started/crash-course/6-use_gpus.html) [CUDA](https://developer.nvidia.com/gpu-accelerated-libraries)
[CUDA](https://towardsdatascience.com/installing-cuda-on-google-cloud-platform-in-10-minutes-9525d874c8c1) [CUDA](https://aws.amazon.com/marketplace/pp/NVIDIA-CUDA-by-NVIDIA/B07KKWXKSX#pdp-pricing) 

## Cloud and Meta Libraries
* [Azure AI](https://azure.microsoft.com/en-us/overview/ai-platform/)
* [AWS's SageMaker](https://aws.amazon.com/machine-learning/) [.](https://cloudacademy.com/course/managing-networking-and-compute-resources-on-google-cloud-platform/demo-attaching-a-gpu-and-installing-cuda-libraries/) and [AMI](https://aws.amazon.com/machine-learning/amis/)
* [Determined](https://determined.ai/product/?gclid=EAIaIQobChMIiuz33uaX7QIVDkWGCh1KzQilEAMYAiAAEgKbQfD_BwE)
* [Google AI](https://cloud.google.com/ai-platform)
* [IBM's Watson](https://www.ibm.com/cloud/ai)
* [Nimbix](https://www.nimbix.net/cuda-application-runtime-performance-in-cloud-naes)
* [Oracle AI](https://www.oracle.com/artificial-intelligence/)


# Application

## Supervised Learning ( **Discriminative** ) 
Typical discriminative models include logistic regression (LR), support vector machines (SVM), conditional random fields (CRFs) (specified over an undirected graph), decision trees, neural networks.

### Artificial Neural networks [( ANN )](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/tree/main/UdemyANN/Hadelin_de_Ponteves) (predicting client decision)
Used mainly for Regression and Classification
"Many studies have shown that ANNs can better model heteroskedasticity i.e. data with high volatility and non-constant variance, given its ability to learn hidden relationships in the data without imposing any fixed relationships in the data. This is something very useful in financial time series forecasting (e.g. stock prices) where data volatility is very high." [[TDS](https://towardsdatascience.com/introduction-to-neural-networks-advantages-and-applications-96851bd1a207#30c1)]. Alternatively, finds application where simpler technologies would suffice ([AWS Predictive Scaling](https://aws.amazon.com/blogs/aws/new-predictive-scaling-for-ec2-powered-by-machine-learning/)), but once AI puts its foot in it inspires and expands towards tackling harder tasks such as [DevOps with Kubernetes](https://thenewstack.io/how-to-tackle-kubernetes-complexity-with-ai-driven-infrastructure-monitoring/), or [MLOps](https://blogs.nvidia.com/blog/2020/09/03/what-is-mlops/) [+](https://ibm-cloud-architecture.github.io/refarch-data-ai-analytics/methodology/MLops/) [+](https://aws.amazon.com/blogs/machine-learning/building-ai-powered-forecasting-automation-with-amazon-forecast-by-applying-mlops/) [+](https://techbeacon.com/enterprise-it/10-ways-machine-learning-can-optimize-devops) all the way to [AIOps](https://www.gartner.com/en/documents/3935362/augment-decision-making-in-devops-using-ai-techniques). 

### Multilayer Perceptrons (MLPs)
Use [Hiddenlayer](https://github.com/waleedka/hiddenlayer) to render a graph of your neural network in Jupyter Notebook, or to a pdf or png file. See Jupyter notebook examples for [TensorFlow](https://github.com/waleedka/hiddenlayer/blob/master/demos/tf_graph.ipynb), [PyTorch](https://github.com/waleedka/hiddenlayer/blob/master/demos/pytorch_graph.ipynb), and [Keras](https://github.com/waleedka/hiddenlayer/blob/master/demos/keras_graph.ipynb) (Phil Ferriere).

### Convolutional Neural Networks [(CNNs)](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/tree/main/UdemyCNN/Hadelin_de_Ponteves) (image classification)
Used Mainly for Machine Vision  [JiaxiangZheng, Py](https://gist.github.com/JiaxiangZheng/a60cc8fe1bf6e20c1a41abc98131d518)

### Recurrent Neural Networks (RNNs) (stock prediction)
Used mainly for Time Series Analysis [Bruno Gonçalves](https://github.com/DataForScience/RNN/blob/master/RNN%20Timeseries.ipynb) (predicting opening stock price)

### Long short-term memory (LSTM) 
Natural Language Processing, [Alex Müller](https://github.com/alexarnimueller/LSTM_peptides)

## Unsupervised Learning ( **Generative** ) 
Typical generative model approaches include naïve Bayes classifiers, Gaussian mixture models, variational autoencoders.

### Self-Organizing Maps ([S](https://github.com/JustGlowing/minisom/blob/master/examples/BasicUsage.ipynb)[OM](https://github.com/dalalbhargav07/Deep-Learning-A-Z/blob/master/Volume%202%20-%20Unsupervised%20Deep%20Learning/Part%204%20-%20Self_Organizing_Maps/Fraud%20Detection.ipynb)) (fraud detection)

[Hadelin de Ponteves](https://github.com/joanby/deeplearning-az/tree/master/datasets): "According to a recent report published by Markets & Markets the Fraud Detection and Prevention Market is going to be worth $33.19 Billion USD by 2021(...) Unsupervised Deep Learning Models (...) will literally come up with an explicit list of customers who potentially cheated on their applications."

### Restricted Boltzmann Machines ([R](https://github.com/MagaliDrumare/How-to-build-a-PyTorch-movies-recommender-with-Restricted-Boltzmann-Machine-RBM)B[M](https://www.youtube.com/watch?v=puux7KZQfsE&feature=youtu.be)) (stochastic Hopfield network)(PyTorch)
Used mainly for dimensionality reduction, classification, regression, collaborative filtering, feature learning, and topic modelling.
[An Introductionto Restricted Boltzmann Machines](https://christian-igel.github.io/paper/AItRBM-proof.pdf)
[Christian Igel](https://christian-igel.github.io/publications.html)


Deep Boltzmann Machines (DBM)
Used Mainly for Recommendation Systems.

### Deep Believe Networks (DBN)
Difference between Deep Belief and Deep Boltzman is that Deep Boltzman is bidirectional on every level.

### Auto-Encoders ([A](https://github.com/Achronus/Machine-Learning-101/wiki/AutoEncoders-(AE))[E](https://colab.research.google.com/github/taruma/hidrokit-nb/blob/master/notebook/taruma_udemy_autoencoders.ipynb))([PyTorch](https://github.com/PacktPublishing/Deep-Learning-Projects-with-PyTorch/blob/master/Section_6/autoencoder.py) Udemy)
Used Mainly for Recommendation Systems. 
[sparse-stacked-and-variational-autoencoder](https://medium.com/@venkatakrishna.jonnalagadda/sparse-stacked-and-variational-autoencoder-efe5bfe73b64)

### Transformers
[NLP](https://medium.com/inside-machine-learning/what-is-a-transformer-d07dd1fbec04#7ad6)
The Transformer is a deep learning model introduced in 2017, used primarily in the field of natural language processing (NLP).
Like recurrent neural networks (RNNs), Transformers are designed to handle sequential data, such as natural language, for tasks such as translation and text summarization. However, unlike RNNs, Transformers do not require that the sequential data be processed in the order.
- [Translation (colab)](https://colab.research.google.com/github/tensorflow/docs/blob/master/site/en/tutorials/text/transformer.ipynb)
- [Attention Is All You Need](https://papers.nips.cc/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf)
- [deep-dive-into-bert](https://searchengineland.com/a-deep-dive-into-bert-how-bert-launched-a-rocket-into-natural-language-understanding-324522)
- [YouTube Transformer Neural Networks - EXPLAINED](https://www.youtube.com/watch?v=TQQlZhbC5ps)
- [TDS:transformers](https://towardsdatascience.com/transformers-141e32e69591)
- [Slavic Languages](https://www.aclweb.org/anthology/W17-1401/) Please note that high volume of attention is given to the analysis of the dependency of semantics and order in which the words appear in a sentence. This perspective is empowered by the fact that most analysis is done on English. In English the semantics is embedded in the sequence  of words. It is not so in Slavic languages. In many instances of short sentences in Polish you can say words in any order and the meaning remains unchanged.
This is so because words themselves are morphing in order to indicate their relation to other words in the sentence.


- [LSTM is dead, long live Transformers!](https://www.youtube.com/watch?v=aFPxIc8Z8XA)
![Boudajenek](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/BERT%20Natural%20Language%20Processing%20Pyramid%202020.PNG)

- [TDS:the-programming-way](https://towardsdatascience.com/understanding-transformers-the-programming-way-f8ed22d112b2)
----
- [Benefits of Noise](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/wiki/Noise-increases-precision!--A-proven-engineering-principle.---EXPLAINED#adding-the-noise-solves-serious-technical-limitation-a-low-precision)

- [Screnshot Blank](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/wiki/Screenshot-security)
- [Main](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN) [Index](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/wiki/Index)

 - [Datasets](https://drive.google.com/drive/folders/1OFNnrHRZPZ3unWdErjLHod8Ibv2FfG1d?usp=sharing)
 - [Protractor](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/wiki/Protractor)
 - [DevOps](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/wiki/DevOps)


