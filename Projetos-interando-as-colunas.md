import pandas as pd

csv = pd.read_csv('alunos.csv')
csvV1 = csv.fillna(0)

csvV1['Notas'].astype(int)
csvV1['Notas_alteradas'] = csvV1['Notas'].apply(lambda x: x*0.4)


print(csvV1)