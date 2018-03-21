[![license](http://kowsari.net/HDLTex_DOI.svg?maxAge=2592000)](https://doi.org/10.1109/ICMLA.2017.0-134)
[![license](https://travis-ci.org/kk7nc/HDLTex.svg?branch=master)](https://travis-ci.org/kk7nc/HDLTex)
[![license](https://img.shields.io/badge/arXiv-1709.08267-red.svg?style=flat)](https://arxiv.org/abs/1709.08267)
[![license](https://img.shields.io/github/license/mashape/apistatus.svg?maxAge=2592104)](https://github.com/kk7nc/HDLTex/blob/master/LICENSE)

**[Hierarchical Deep Learning for Text Classification (HDLTex)](https://arxiv.org/abs/1709.08267)** is the [[machine learning]] task with the "hierarchical labeled" data (a classification or categorization). Since the examples given to the learner are hierarchical labeled, the evaluation  is based on the accuracy or [[F1-measure]] based on multi level of the model hierarchy. This model have been used for text classification, as in HDLTex: Hierarchical Deep Learning for Text Classification where HDLTex employs stacks of deep learning architectures to provide specialized understanding at each level of the document hierarchy.

Approaches as part of HDLTex include:

* [[convolution neural network]]
* [[recurrent neural network]]
* [[Deep neural network]]

**Hierarchical Deep Learning**

The primary contribution of this technique is [[hierarchical classification]] of [[documents]]. A traditional [[multi-class classification]] technique can work well for a limited number classes, but performance drops with increasing number of [[classes]], as is present in hierarchically organized documents. Many techniques works on [Hierarchical Attention for text classification](http://www.aclweb.org/anthology/N16-1174). In hierarchical deep learning model, this problem is solved by creating [[architectures]] that specialize [[deep learning]] approaches for their level of the document hierarchy. The structure of Hierarchical Deep Learning for Text (HDLTex) architecture for each deep learning model could be DNN, CNN, and/or RNN.
![picture](http://kowsari.net/____impro/1/onewebmedia/HDLTex.png?etag=W%2F%22c90cd-59c4019b%22&sourceContentType=image%2Fpng&ignoreAspectRatio&resize=821%2B326&extract=0%2B0%2B821%2B325?raw=false "HDLTex as both Hierarchy lavel are DNN")

**Method of moments**
[[Document classification]] is an important problem to address, given the growing size of scientific literature and other document sets. When documents are organized hierarchically, multi-class approaches are difficult to apply using traditional [[supervised learning]] methods. HDLTex combines multiple [[deep learning]] approaches to produce hierarchical classifications. The [[deep learning]] methods can provide improvements for document classification and that they provide flexibility to classify documents within a hierarchy. Hence, they provide extensions over current methods for document classification that only consider the multi-class problem. The methods described as HDLTex can improved in multiple ways. Additional training and testing with other hierarchically structured document data sets will continue to identify architectures that work best for these problems. Also, it is possible to extend the hierarchy to more than two levels to capture more of the complexity in the hierarchical classification. For example, if keywords are treated as ordered then the hierarchy continues down multiple levels. HDLTex can also be applied to [[unlabeled]] ([[unsupervised]]) documents, such as those found in [[news]] or other media outlets.


![picture](https://upload.wikimedia.org/wikipedia/commons/7/71/OverView.jpg "HDLTex as both Hierarchy lavel are DNN")

