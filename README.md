## EXNO-3-DS

# AIM:
To read the given data and perform Feature Encoding and Transformation process and save the data to a file.

# ALGORITHM:
STEP 1:Read the given Data.

STEP 2:Clean the Data Set using Data Cleaning Process.

STEP 3:Apply Feature Encoding for the feature in the data set.

STEP 4:Apply Feature Transformation for the feature in the data set.

STEP 5:Save the data to the file.

# FEATURE ENCODING:
1. Ordinal Encoding
An ordinal encoding involves mapping each unique label to an integer value. This type of encoding is really only appropriate if there is a known relationship between the categories. This relationship does exist for some of the variables in our dataset, and ideally, this should be harnessed when preparing the data.

2. Label Encoding
Label encoding is a simple and straight forward approach. This converts each value in a categorical column into a numerical value. Each value in a categorical column is called Label.

3. Binary Encoding
Binary encoding converts a category into binary digits. Each binary digit creates one feature column. If there are n unique categories, then binary encoding results in the only log(base 2)ⁿ features.

4. One Hot Encoding
We use this categorical data encoding technique when the features are nominal(do not have any order). In one hot encoding, for each level of a categorical feature, we create a new variable. Each category is mapped with a binary variable containing either 0 or 1. Here, 0 represents the absence, and 1 represents the presence of that category.

# Methods Used for Data Transformation:
  # 1. FUNCTION TRANSFORMATION
• Log Transformation

• Reciprocal Transformation

• Square Root Transformation

• Square Transformation

  # 2. POWER TRANSFORMATION
• Boxcox method

• Yeojohnson method

# CODING AND OUTPUT:

```
/*
import pandas as pd
df = pd.read_csv(r"C:\Users\gowsa\Encoding Data.csv")
df
*/
```


<img width="352" height="431" alt="Screenshot 2026-11-27 114006" src="https://github.com/user-attachments/assets/74f58a39-fe6d-478f-9f4e-5e2853f82c20" />


```
/*
from sklearn.preprocessing import LabelEncoder,OrdinalEncoder
pm=['Hot','Warm','Cold']
e1=OrdinalEncoder(categories=[pm])
e1.fit_transform(df[['ord_2']])
*/
```


<img width="222" height="228" alt="Screenshot 2026-11-27 114027" src="https://github.com/user-attachments/assets/3a56cab4-63fa-485a-af6a-e1d1c553fb8c" />


```
/*
df['bo2']=e1.fit_transform(df[['ord_2']])
df
*/
```


<img width="375" height="441" alt="Screenshot 2026-11-27 114042" src="https://github.com/user-attachments/assets/4c71efed-fcbf-40f2-8f6f-2e36c197e2ab" />


```
/*
le=LabelEncoder()
dfc=df.copy()
dfc['ord_2']=le.fit_transform(dfc['ord_2'])
dfc
*/
```


<img width="392" height="443" alt="Screenshot 2026-11-27 114056" src="https://github.com/user-attachments/assets/ce7b5925-af3e-464f-882e-f833ef1e307b" />


```
/*
from sklearn.preprocessing import OneHotEncoder
ohe=OneHotEncoder(sparse_output=False)
df2=df.copy()
enc=pd.DataFrame(ohe.fit_transform(df2[['nom_0']]))
df2=pd.concat([df2,enc],axis=1)
df2
*/
```


<img width="475" height="437" alt="Screenshot 2026-11-27 114111" src="https://github.com/user-attachments/assets/429e431d-dcf4-4b88-be60-2a4ec7f69324" />


```
/*
pd.get_dummies(df, columns=["nom_0"])
*/
```


<img width="642" height="436" alt="Screenshot 2026-11-27 114126" src="https://github.com/user-attachments/assets/b3dea5cf-20a6-4778-85a5-df1653f93e3f" />


```
/*
pip install --upgrade category_encoders
*/
```


<img width="1353" height="407" alt="Screenshot 2026-11-27 114159" src="https://github.com/user-attachments/assets/ddc25b86-2fcf-4797-90cd-bd1060c122e1" />


```
/*
from category_encoders import BinaryEncoder
import pandas as pd
df = pd.read_csv(r"C:\Users\gowsa\data.csv")
df
*/
```


<img width="521" height="435" alt="Screenshot 2026-11-27 114212" src="https://github.com/user-attachments/assets/e1b70cda-f857-41fc-824f-b949a28d1833" />


```
/*
from category_encoders import TargetEncoder
te=TargetEncoder()
cc=df.copy()
new=te.fit_transform(X=cc["City"],y=cc["Target"])
cc=pd.concat([cc,new],axis=1)
cc
*/
```


<img width="601" height="430" alt="Screenshot 2026-11-27 114225" src="https://github.com/user-attachments/assets/912400bd-02f2-4dac-85dd-3ce106f8ae36" />


```
/*
import pandas as pd
from scipy import stats
import numpy as np
df = pd.read_csv(r"C:\Users\gowsa\Data_to_Transform.csv")
df
*/
```


<img width="868" height="516" alt="Screenshot 2026-11-27 114238" src="https://github.com/user-attachments/assets/af5b8111-dda2-4760-95cf-db3fe76d2668" />



```
/*
df.skew()
*/
```


<img width="333" height="115" alt="Screenshot 2026-11-27 114248" src="https://github.com/user-attachments/assets/4c93f93a-e059-4915-89d7-01a59197d158" />


```
/*
np.log(df["Highly Positive Skew"])
*/
```


<img width="546" height="275" alt="Screenshot 2026-11-27 114300" src="https://github.com/user-attachments/assets/c8f46613-0bfd-4c96-bdc0-891545756df9" />


```
/*
np.reciprocal(df["Moderate Positive Skew"])
*/
```


<img width="637" height="275" alt="Screenshot 2026-11-27 114354" src="https://github.com/user-attachments/assets/91ec8950-ac7a-4501-bb67-131010d6ef32" />


```
/*
np.sqrt(df["Highly Positive Skew"])
*/
```


<img width="618" height="270" alt="Screenshot 2026-11-27 114404" src="https://github.com/user-attachments/assets/d09ff885-7e0a-4609-bba7-98459c8965b4" />


```
/*
np.square(df["Highly Positive Skew"])
*/
```


<img width="578" height="267" alt="Screenshot 2026-11-27 114415" src="https://github.com/user-attachments/assets/4941ec44-8764-459f-ae1a-a57900654e53" />


```
/*
df["Highly Positive Skew_boxcox"],parameter=stats.boxcox(df["Highly Positive Skew"])
df
*/
```


<img width="1122" height="511" alt="Screenshot 2026-11-27 114453" src="https://github.com/user-attachments/assets/f4d765e5-7088-4ca6-8190-251de462f916" />


```
/*
df.skew()
*/
```


<img width="472" height="151" alt="Screenshot 2026-11-27 114603" src="https://github.com/user-attachments/assets/4d0cc75e-ed6a-4c3f-9e92-e632f9e97536" />


```
/*
df["Highly Negative Skew_yeojohnson"],parameter=stats.yeojohnson(df["Highly Negative Skew"])
df.skew()
*/
```


<img width="462" height="167" alt="Screenshot 2026-11-27 114617" src="https://github.com/user-attachments/assets/0ff62f46-31c1-4cf9-b519-deb1b19fb371" />


```
/*
from sklearn.preprocessing import QuantileTransformer
qt=QuantileTransformer(output_distribution='normal')
df['Moderate Negative Skew_1']=qt.fit_transform(df[['Moderate Negative Skew']])
df
*/
```


<img width="1332" height="535" alt="Screenshot 2026-11-27 114641" src="https://github.com/user-attachments/assets/b3129960-f50e-4ab2-8a16-df95f134ee4b" />


```
/*
import seaborn as sns
import statsmodels.api as sm
import matplotlib.pyplot as plt
sm.qqplot(df['Moderate Negative Skew'],line='45')
plt.show()
*/
```


<img width="795" height="540" alt="Screenshot 2026-11-27 114657" src="https://github.com/user-attachments/assets/bdf9ffdd-310b-4e09-a9bb-b500d413c1eb" />


```
/*
sm.qqplot(np.reciprocal(df['Moderate Negative Skew']),line='45')
plt.show()
*/
```


<img width="782" height="542" alt="Screenshot 2026-11-27 114709" src="https://github.com/user-attachments/assets/f5c0e009-2f8e-4bd2-bfc5-03d1b8b746e0" />


```
/*
sm.qqplot(df['Moderate Negative Skew_1'],line='45')
plt.show()
*/
```


<img width="761" height="542" alt="Screenshot 2026-11-27 114723" src="https://github.com/user-attachments/assets/7b89d196-68ec-4e33-8e10-7f68315d725f" />


```
/*
df["Highly Negative Skew_1"]=qt.fit_transform(df[['Highly Negative Skew']])
sm.qqplot(df['Highly Negative Skew'],line='45')
plt.show()
*/
```


<img width="765" height="532" alt="Screenshot 2026-11-27 114743" src="https://github.com/user-attachments/assets/c226f72b-18b9-4974-b53b-e1f2fc8aec1f" />


```
/*
sm.qqplot(df['Highly Negative Skew_1'],line='45')
plt.show()
*/
```


<img width="743" height="536" alt="Screenshot 2026-11-27 114906" src="https://github.com/user-attachments/assets/c36e050c-2199-42a4-a734-5f1e9f191b5d" />


```
/*
import pandas as pd
from sklearn.preprocessing import QuantileTransformer
dt = pd.read_csv(r"C:\Users\gowsa\titanic_dataset.csv")
qt=QuantileTransformer(output_distribution='normal',n_quantiles=891)
dt["Age_1"]=qt.fit_transform(dt[["Age"]])
sm.qqplot(dt["Age"],line='45')
plt.show()
*/
```


<img width="736" height="540" alt="Screenshot 2026-11-27 114920" src="https://github.com/user-attachments/assets/32e9865f-b328-4205-a29c-87a30566fa11" />


```
/*
sm.qqplot(dt["Age_1"],line='45')
plt.show()
*/
```



<img width="748" height="542" alt="Screenshot 2026-11-27 114935" src="https://github.com/user-attachments/assets/2cb32b2d-5fe4-4644-8027-597ee324078f" />




# RESULT:
       Feature Encoding and Feature Transformation techniques were successfully applied to the given dataset.

       
