Lets use the matplotlib python library to plot the data set  
```
from sklearn.datasets import load_iris
import matplotlib.pyplot as plt
```
load the data set
```
iris=load_iris()
```
Graph the sepal length 
```
# extract column 1 from the array 
# iris.data[:,[0]]

plt.plot(iris.data[:,[0]])
plt.title('iris')  
plt.ylabel('sepal length (cm)')
plt.show(block=False)
```
![iris sepal length](https://github.com/ksator/Machine_Learning_with_Python/blob/master/resources/sepal_length.png)  

