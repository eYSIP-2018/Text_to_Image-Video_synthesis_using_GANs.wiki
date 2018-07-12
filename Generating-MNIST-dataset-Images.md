## Generation of MNIST images using Deep convolutional Generative adversarial networks
![DCGAN.png](https://deeplearning4j.org/img/GANs.png)

* One neural network, called the generator, generates new data instances, while the other, the discriminator, evaluates them for authenticity; i.e. the discriminator decides whether each instance of data it reviews belongs to the actual training dataset or not.

* The discriminator network is a standard convolutional network that can categorize the images fed to it, a binomial classifier labeling images as real or fake. The generator is an inverse convolutional network, in a sense: While a standard convolutional classifier takes an image and downsamples it to produce a probability, the generator takes a vector of random noise and upsamples it to an image. The first throws away data through downsampling techniques like maxpooling, and the second generates new data.

* Both nets are trying to optimize a different and opposing objective function, or loss function, in a zero-zum game. This is essentially an actor-critic model. As the discriminator changes its behavior, so does the generator, and vice versa. Their losses push against each other.




## Training the Model 
* First Navigate to the MNIST folder and open the DCGAN.ipynb
* Run all the cells in this ipynb and make sure You Run the model for 50 epochs
* You will find some of the output in the last cell 
* The models are saved in `./data/model` directory 
* The results are stored in  `./data/images` directory

## Testing the Model

