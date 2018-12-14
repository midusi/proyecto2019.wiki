# Detección de atributos faciales

La detección de atributos faciales consiste en determinar si una persona tiene cierta característica en o alrededor de su cara. Puede ser una particularidad de la cara misma, del pelo, o algún accesorio que tenga puesto. La gran mayoría de atributos son binarios (tiene o no) pero algunos pueden ser numéricos como la edad.

## Métodos

* [FaceNet: A Unified Embedding for Face Recognition and Clustering](https://arxiv.org/abs/1503.03832) Este método es la base para lo que vamos a hacer. La idea es entrenar una red que genere un vector de 128 elementos llamado un "embedding" que sirva para describir caras y compararlas. En base a eso generalmente se entrena un clasificador de caras para identificar personas. Nosotros vamos a usar esta red (o metodología) para detectar atributos.
    * Tutoriales (no interesa la implementación particular sino la idea del embedding):
    * [Building a Facial Recognition Pipeline with Deep Learning in Tensorflow](https://hackernoon.com/building-a-facial-recognition-pipeline-with-deep-learning-in-tensorflow-66e7645015b8)
    * [Modern Face Recognition with Deep Learning](https://medium.com/@ageitgey/machine-learning-is-fun-part-4-modern-face-recognition-with-deep-learning-c3cffc121d78)
    * [Deep face recognition with Keras, Dlib and OpenCV](http://krasserm.github.io/2018/02/07/deep-face-recognition/)
    * [Understanding Facial Recognition Through OpenFace](https://blog.algorithmia.com/understanding-facial-recognition-openface/)
* [Facenet+atributos](http://personal.ie.cuhk.edu.hk/~ccloy/files/deep_learning_face.pdf)
* [All-in-one CNN for face analysis](https://ieeexplore.ieee.org/document/7961718) localización y atributos todo en la misma cnn
* [Universal embeddings from attributes](http://www.cs.cmu.edu/~inigam/assets/uni_embed.pdf) Como el anterior pero con embeddings
 
## Librerías
* [OpenFace](https://cmusatyalab.github.io/openface/) tiene utilidades para reconocimiento de caras pero como parte de pipeline tiene detección de rostros, alineamiento, localización de puntos claves, etc.


## Bases de datos

### [CelebFaces Attributes Dataset (CelebA)](http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html)
* Muestras: 
* Atributos: son 40. anteojos, bigote, sonrisa,rulos, sombrero, flequillo, nariz puntiaguda(!), cara redonda(!) y otros.
* [dataset en kaggle](https://www.kaggle.com/jessicali9530/celeba-dataset) (el otro tiene links que no funcionan)

### [ChaLearn Faces of the World (FoTW) Track 1: Apparent age](https://competitions.codalab.org/competitions/7511)
* Muestras: 
* Atributos: Edad aparente (no real)
* Requiere registrarse
* Formato: Matlab ( [loadmat](https://docs.scipy.org/doc/scipy/reference/tutorial/io.html))

### [ChaLearn Faces of the World (FoTW) Track 2: Accesories](https://competitions.codalab.org/competitions/8411#participate)
* Muestras: 8000+4000 imágenes (train/test)
* Atributos: Accesorios (aros, sombrero, bigote, collar, corbata, vincha)
* Requiere registrarse



### [ChaLearn Faces of the World (FoTW) Track 3: Smiles and Gender](https://competitions.codalab.org/competitions/8421#participate-get-data)
* Muestras: 8000 imágenes
* Atributos: Género y sonrisa
* Requiere registrarse
* [link 2](http://chalearnlap.cvc.uab.es/dataset/19/description/#) (requiere registrarse también)


### [Expression in the Wild (ExpW)](http://mmlab.ie.cuhk.edu.hk/projects/socialrelation/index.html)
* Atributos: "angry" "disgust" "fear" "happy" "sad" "surprise" "neutral"
* Muestras:
*[link](https://drive.google.com/drive/folders/1o482LUaUxvaWRmunmjiYeHnoEqCgS_Jh)


### Otros datasets
* [Primeras impresiones](http://chalearnlap.cvc.uab.es/dataset/20/description/) (ChaLearn 2016) En base a un video de 20s clasificar en 5 categorías de personalidad. 
* [Crossmodal biometric matching](http://www.robots.ox.ac.uk/~vgg/research/CMBiometrics/) Matchea caras con voces pero podemos usar las caras y la anotación de nacionalidad/género.
* [Labeled Faces in the Wild (LFW)](http://vis-www.cs.umass.edu/lfw/) Este es el dataset de rostros más conocido. Tiene anotaciones de género.
* [60 Bases de datos de caras](https://www.kairos.com/blog/60-facial-recognition-databases). Un montón. La mayoría para identificación de personas. En gral no tienen atributos útiles más allá del género quizás.