
ICP code is located here: [https://github.com/josiahconely/python-machine-learning/blob/master/Python_Lesson6/Python_Lesson6/ICP6.py](https://github.com/josiahconely/python-machine-learning/blob/master/Python_Lesson6/Python_Lesson6/ICP6.py)



for the first part I was required to remove outliers from the data: 

 for this, I removed any row where the data was more than 3 standard deviations away from the mean of the column:

![](https://github.com/josiahconely/python-machine-learning/blob/master/wiki%20photos/ICP6%201.JPG)

**The result was that the figure which looked like this:** 

![](https://github.com/josiahconely/python-machine-learning/blob/master/wiki%20photos/ICP%206%203.JPG)
 
**now was much tighter and looked like this:**



![](https://github.com/josiahconely/python-machine-learning/blob/master/wiki%20photos/ICP6%204.JPG)


For part two I decided to use:

**this code normalized the Summary column**

![](https://github.com/josiahconely/python-machine-learning/blob/master/wiki%20photos/ICP%206%205.JPG)

I used as independent: 'Summary','Humidity', 'Wind Speed (km/h)','Visibility (km)', 'Pressure (millibars)'
Dependant was Temperature (C)

#removes any nulls
X.fillna(X.mean())
Y.fillna(Y.mean())

![](https://github.com/josiahconely/python-machine-learning/blob/master/wiki%20photos/ICP6%207.JPG)



The result was: 
0.45596285222412436
rmse 49.71645929685344


