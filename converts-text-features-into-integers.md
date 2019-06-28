## LabelEncoder
LabelEncoder is an encoder available in the SciKit python library.  
It converts categorical values (text features) into integers, which machine learning algorithms can better understand.  
It encodes labels with value between 0 and N-1.  

Example: 

```
>>> # import the preprocessing package from sklearn 
>>> from sklearn import preprocessing
>>> # instanciate the class LabelEncoder 
>>> le = preprocessing.LabelEncoder()
>>> # apply the method fit to fit the instance of labelencoder 
>>> le.fit([1, 2, 2, 2, 6])
LabelEncoder()
>>> # there are 3 classes
>>> le.classes_
array([1, 2, 6])
>>> list(le.classes_)
[1, 2, 6]
>>> # Apply the method transform to the instance of labelencoder. This will encode labels 
>>> le.transform([1, 2, 1, 6, 6])
array([0, 1, 0, 2, 2])
>>> list(le.transform([1, 2, 1, 6, 6]))
[0, 1, 0, 2, 2]
>>> # Apply the method inverse_transform to the instance of labelencoder to get the original encoding
>>> le.inverse_transform([0, 0, 1, 0, 2])
array([1, 1, 2, 1, 6])
>>> list(le.inverse_transform([0, 0, 1, 0, 2]))
[1, 1, 2, 1, 6]
```

LabelEncoder can also be used to transform non-numerical labels to numerical labels.  
```
>>> # import the preprocessing package from sklearn 
>>> from sklearn import preprocessing
>>> # instanciate the class LabelEncoder 
>>> le = preprocessing.LabelEncoder()
>>> # apply the method fit to fit the instance of labelencoder 
>>> le.fit(["France", "Spain", "France", "Germany", "Germany", "Germany"])
LabelEncoder()
# there are 3 classes
>>> le.classes_
array(['France', 'Germany', 'Spain'], dtype='<U7')
>>> list(le.classes_)
['France', 'Germany', 'Spain']
>>> # apply the method transform to the instance of labelencoder class. this will encode labels 
>>> le.transform(['Germany', 'Germany', 'Spain', 'France', 'Germany']) 
array([1, 1, 2, 0, 1])
>>> list(le.transform(['Germany', 'Germany', 'Spain', 'France', 'Germany']))
[1, 1, 2, 0, 1]
>>> # apply the method inverse_transform to the instance of labelencoder class to get the original encoding
>>> le.inverse_transform([2, 2, 1])
array(['Spain', 'Spain', 'Germany'], dtype='<U7')
>>> list(le.inverse_transform([2, 2, 1]))
['Spain', 'Spain', 'Germany']
```

