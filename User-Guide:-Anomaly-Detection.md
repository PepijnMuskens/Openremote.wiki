# **_WARNING: This Feature is currently still in development and not yet implemented in the main codebase_**

OpenRemote includes the functionality to set up anomaly detection on all numeric attributes. This can be useful when you want to keep track of all the times a sensor sends an abnormal datapoint or if you want to be notified when such an datapoint is received. 

_Image of history chart with anomaly marked here_

# Detection methods
Currently there are 3 different types of detection methods you can use when configuring the anomaly detection on an attribute. All of these have their strengths and weaknesses based on the different types of data they receive.

## Range
This is the simples method to detect an outlier. To validate a datapoint it will look at a period of time before that datapoint, find the highest and lowest value and add an error margin on top of those values. These new minimum and maximum values will be the limit in which an point will be valid and any value outside these boundaries will be marked as an anomaly. The error margin and period of time the detection method uses can both be changed when configuring the method.
![image](https://github.com/PepijnMuskens/Openremote/assets/79635315/196c72e2-eb70-43be-a3cc-c321e12c75c9)
The advantage of this method is that it's easy to understand but can still detect the larger outliers. However it falls short when detecting a big increase during a time where the data is already far below the maximum value.


## Change
The change method works in a similar way to the Range method. It also looks at a previous period of data but instead of checking the value of the datapoints it calculates the difference between all points to get the largest increase and decrease in that period. 
![image](https://github.com/PepijnMuskens/Openremote/assets/79635315/20d71f48-2130-4714-9e47-2855a02dd47e)
