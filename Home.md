Welcome to the machine-learning wiki!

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
