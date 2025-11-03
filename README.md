import pandas as pd

df = pd.read_csv("mall_customers.csv")

df.drop_duplicates(inplace=True)
df['Gender'].fillna("Unknown", inplace=True)
df['Age'].fillna(df['Age'].mean(), inplace=True)
df['Join_Date'].fillna("01-01-2023", inplace=True)
df['Gender'] = df['Gender'].str.lower()
df['City'] = df['City'].str.title()
df['Join_Date'] = pd.to_datetime(df['Join_Date'], errors='coerce')
df.columns = df.columns.str.lower().str.replace(" ", "_")
df['age'] = df['age'].astype(int)

df.to_csv("mall_customers_cleaned.csv", index=False)
print("Cleaning complete!")
