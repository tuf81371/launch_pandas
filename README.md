# launch_pandas
Launch Pandas 

# Reading Data
pd.read_excel()
pd.DataFrame()

# Exploring Data
df.head()
df.columns
df.info()
df.describe()

# Accessing Data
df["column_name"]
df[["column1", "column2"]]

# Iteration
df.iterrows()

# Grouping and Aggregation
df.groupby()
.sum()   
.count()  
.mean()
.max()
.min()
.median()

# Data Transformation
.reset_index()
.drop_duplicates()
.rename()

# Filtering
df[df["column"] == value]
df[df["column"] > value]

# Sorting
.sort_values()

# Unique Values and Counts
.unique()
.value_counts()

# Missing Data
.isnull()
.isnull().sum()
.dropna()
.fillna()

# Combining Data
pd.merge()

# Pivot Tables
pd.pivot_table()

# Exporting Data
.to_excel()
.to_csv()
