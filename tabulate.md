https://towardsdatascience.com/3-simple-ways-to-quick-generate-text-based-tables-in-python-6db88ac0eed5


```python
df =   [["Chi", "Vietnam","Graduate"], 
        ["John","USA","Graduate"], 
        ["Lily","Belgium","Graduate"]]
  
#define header names
col_names = ["Name", "Country", "Program"]
  
#display table
print(tabulate(df, headers=col_names))
```