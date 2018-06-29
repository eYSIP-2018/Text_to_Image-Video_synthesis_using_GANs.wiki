## Day 1 (24th May 2018)

* Learning how GAN works
* Following are reference links:
  - https://www.youtube.com/watch?v=HN9NRhm9waY1. 
  - https://www.youtube.com/watch?v=Sw9r8CL98N0&t=257s
  - https://www.kdnuggets.com/2017/01/generative-adversarial-networks-hot-topic-machine-learning.html
  - https://www.analyticsvidhya.com/blog/2017/06/introductory-generative-adversarial-networks-gans/

---
## Day 2 (25th May 2018)

* Made the first report
* Found out about TGAN-C for video generation from caption ([refer](https://arxiv.org/pdf/1804.08264.pdf))
* Started learning PyTorch

---
## Day 3 (26th May 2018)

* 
* 

---
## Day 4 (28th May 2018)

* 
* 

---
## Day 5 (29th May 2018)
* 
* 

---
## June 2, 2018
* https://github.com/aelnouby/Text-to-Image-Synthesis
for text to image synthesis-- with modifications

## June 19, 2018
Progress so far,
* New model for text to image synthesis using stackGAN, trained on MSCoco and flowers and birds dataset.
    * https://github.com/hanzhanggit/StackGAN-Pytorch : stackGAN code reference
    * https://arxiv.org/pdf/1612.03242v2.pdf : stackGAN paper
    * Text embeddings for flowers and birds from : https://github.com/reedscot/cvpr2016 
      * Installed lua and torch 
      * Got the text embeddings from lua code from pre-trained model from cvpr2016
    * Text embeddings for MSCoco dataset from : https://github.com/hanzhanggit/StackGAN-Pytorch
* Video generation model using temporalGAN: without conditioning 
    * https://github.com/dandelin/Temporal-GAN-Pytorch : code
    * https://arxiv.org/pdf/1611.06624.pdf : paper
    * http://www.nada.kth.se/cvap/actions/ : dataset, grey scale videos of human actions.
* Text embeddings generation : 
    * Using pre-trained, Facebook's InferSent model.
    * Gives 4096 dimensional vector as output, to be down-sampled to 1024 first then 128.
    * Went through skipThought model as well.
    * Faced problem with pip3 while installing nltk. Kalind sir fixed it.
    * https://github.com/facebookresearch/InferSent : code 
* Microsoft dataset(captions) for text to video generation : https://www.microsoft.com/en-us/download/details.aspx?id=52422   

## 20 June, 2018
* Made presentation for Friday.
* Kept Birds dataset for training, stack II gan.
## 21 June, 2018
* Presentation preparation
## 22 June, 2018
* Presentation
## 23 June, 2018
* Started to train tgan on moving mnist dataset.
## 25 June, 2018
* Results of tgan not satisfactory.
* Found a new model, MoCoGAN.
* MoCoGAN paper: https://arxiv.org/pdf/1707.04993.pdf
* MoCoGAN code: https://github.com/sergeytulyakov/mocogan
* training : https://github.com/sergeytulyakov/mocogan/wiki/Training-MoCoGAN

## 27 June, 2018
* Training mocogan on kth dataset

## 29 June, 2018
* Training mocogan on kth dataset with only videos with static camera.
