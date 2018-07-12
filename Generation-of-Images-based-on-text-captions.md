## Generation of images form text using StackGAN 
![StackGAN.png](https://github.com/hanzhanggit/StackGAN/raw/master/examples/framework.jpg)

* We First convert The text caption to a 1024 byte text embedding that captures all the important details and use this embedding to generate images.
* StackGAN employs two gans in series to generate high-quality images. StackGAN produces high-quality images from a text description.  It relies on two GAN networks. The Stage-I GAN generates low-resolution images and the Stage-II GAN takes these as input and generates high-resolution images.
* Input to both the GANs is the random image data concatenated with the word embedding rather than just random noise.

## Downloading Neccessary files to Train this Model
* Datasets and files to be downloaded to train COCO model 
  * Download text embeddings to [train coco](https://drive.google.com/file/d/0B3y_msrWZaXLQXVzOENCY2E3TlU/view) and [test coco](https://drive.google.com/file/d/0B3y_msrWZaXLeEs5MTg0RC1fa0U/view)
  * Unzip the contents into `data/coco/train` and `data/coco/test`
  * Download COCO [image data](mscoco.org/dataset/#download) and unzip all the train and test images in the `data/coco/images` folder 
* Datasets and files to be downloaded for birds and flowers dataset
  * Download text embeddings for [birds](https://drive.google.com/open?id=0B3y_msrWZaXLT1BZdVdycDY5TEE) and for [flowers](https://drive.google.com/open?id=0B3y_msrWZaXLaUc0UXpmcnhaVmM)
  * Download Image data for [birds](http://www.vision.caltech.edu/visipedia-data/CUB-200-2011/CUB_200_2011.tgz) and [flowers](http://www.robots.ox.ac.uk/~vgg/data/flowers/102/102flowers.tgz) and save them to Data/birds and Data/flowers
  * Download the text encoders for [birds](https://drive.google.com/open?id=0B0ywwgffWnLLU0F3UHA3NzFTNEE), [flowers](https://drive.google.com/open?id=0B0ywwgffWnLLZUt0UmQ1LU1oWlU) and [coco](https://drive.google.com/open?id=0B0ywwgffWnLLeVNmVVV6OHBDUFE) puth them in /code

## Training 
* To train the COCO image model Stage 1 for 120 epochs. You can make any changes to the hyper parameters in coco_s1.yml
`python3 main.py −−cfg cfg/coco_s1 .yml`
* After Training find the location for the Trained model in `/output` and put this location in coco_s2.yml
* To Train the COCO image model for Stage 2 for 120 epochs. You can make changes in coco_s2.yml 
`python3 main.py −−cfg cfg/coco_s2.yml`
* Similarly to train flowers and images models you can follow the same steps but use the corresponding YML file
* The Birds and flowers models will need to be trained for 600 epochs 

## Testing the Trained image model
* To Test the COCO image model open the demo_coco.ipynb file and put the location of the trained model
* To Test the birds image model and flowers image model open their ipython notebooks and put the location of the trained model 





