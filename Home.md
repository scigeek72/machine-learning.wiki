Welcome to the machine-learning wiki!
## 08/12/2016

## Titanic Practice Project

* The following code got me 80.02%
```
def predictions_3(data):
    """ Model with multiple features. Makes a prediction with an accuracy of at least 80%. """
    
    predictions = []
    for _, passenger in data.iterrows():
        
        # Remove the 'pass' statement below 
        # and write your prediction conditions here
        if passenger['Sex'] == 'female':
            if passenger['Age'] <= 10 and passenger['Parch'] < 2 and passenger['SibSp'] > 2:
                predictions.append(0)
            elif passenger['Pclass'] == 3 and passenger['Fare'] < 7:
                predictions.append(0)
            else:
                predictions.append(1)
        else:
            if passenger['Age'] < 10:
                predictions.append(1)
            elif passenger['Pclass'] == 2 and passenger['SibSp'] == 1 and passenger['Parch'] == 1:
                predictions.append(0)
            elif passenger['Pclass'] == 3 and passenger['SibSp'] == 1 and passenger['Parch']==1:
                if (passenger['Age'] < 20) or ((passenger['Age'] >= 30 and passenger['Age'] < 40)):
                    predictions.append(0)
                else:
                    predictions.append(1)
            elif passenger['Pclass'] == 1 and passenger['SibSp'] == 1 and passenger['Parch']==1:
                if passenger['Age'] > 40 and passenger['Age'] < 60:
                    predictions.append(0)
                else:
                    predictions.append(1)
            else:
                 predictions.append(0)

                    
    # Return our predictions
    return pd.Series(predictions)

# Make the predictions
predictions = predictions_3(data)
```

## 08/07/2016
### Useful codes learned:
* pandas dataframe, to go through the rows one at a time, do the following (assuming df is the data frame)
```
for i,row in df.iterrows():
   print i,' ', row['field name'] 

# i, gives you the index of the row
# filed name is the desired field name of the df to do any specific calculation on that field for that row.
quite useful
```