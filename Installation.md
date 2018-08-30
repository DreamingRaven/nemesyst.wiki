## Installation

You will first have to install/ verify a few key dependancies.

* Python [3.7](https://www.python.org/downloads/release/python-370/) ( min 3.6+ )
    * [PyMongo](https://api.mongodb.com/python/current/)
* [Bash](https://www.gnu.org/software/bash/)
* [MongoDb](https://www.mongodb.com/)
* [Keras](https://keras.io/)
* [Tensorflow](https://www.tensorflow.org/) ( Needs [NVIDIA](https://www.nvidia.com/en-gb/) [GPU](https://en.wikipedia.org/wiki/Graphics_processing_unit) )

If any have been left out please create an issue and post any log messages.

Then simply: *
````
git clone https://github.com/DreamingRaven/Nemesyst
````
````
./Nemesyst/nemesyst.py --toUpdate
````

Other than those that should be all you need, as dependanices have been kept to as few as needed to make a good extensible result.


\* Note: This system is being developed on linux (Arch Linux) and since the focus is not cross platform there has been no checking for windows support, meaning it may need tinkering if you would like to run it on windows, although I have made every attempt to make this as straight forward as possible, with minimal dependencies and sanitising paths for cross platform use.
