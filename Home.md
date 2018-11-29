# Detección de atributos faciales

La detección de atributos faciales consiste en determinar si una persona tiene cierta característica en o alrededor de su cara. Puede ser una particularidad de la cara misma, del pelo, o algún accesorio que tenga puesto. La gran mayoría de atributos son binarios (tiene o no) pero algunos pueden ser numéricos como la edad.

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