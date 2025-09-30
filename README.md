# construindo_uma-analise-de-dados-com-Python
import pandas as pd
dados = pd.read_csv("https://docs.google.com/spreadsheets/d/e/2PACX-1vResfZtKfATsuGT-EgsyFoPaezv8XxIBx_PRpQRd-U3-uyIG2bQzA_-zmp9QEUhz2S6361yOTzsf6h9/pub?gid=373547015&single=true&output=csv")
dados.hist()
array([[<Axes: title={'center': 'Quantos dias por semana você pratica atividades físicas?'}>,
        <Axes: title={'center': 'Quantas porções de frutas você consome em uma semana?'}>],
       [<Axes: title={'center': 'Quantas horas de sono você costuma ter em uma noite durante a semana?'}>,
        <Axes: title={'center': 'Quantas bebidas açucaradas (refrigerantes, sucos de caixinha ou energéticos) você consome em uma semana?'}>],
       [<Axes: title={'center': 'Quantas horas por semana você passa assistindo a vídeos, filmes e/ou séries em dispositivos móveis (celular, tablet, etc.)?'}>,
        <Axes: >]], dtype=object)
        dados["Quantos dias por semana você pratica atividades físicas?"].hist()
        <Axes: >
dados["Quantas porções de frutas você consome em uma semana?"].hist()
<Axes: >
dados["Quantas horas de sono você costuma ter em uma noite durante a semana?"].value_counts()
dados["Quantas bebidas açucaradas (refrigerantes, sucos de caixinha ou energéticos) você consome em uma semana?"].value_counts()
dados.describe()
media_sono = dados["Quantas horas de sono você costuma ter em uma noite durante a semana?"].mean()
mediana_sono = dados["Quantas horas de sono você costuma ter em uma noite durante a semana?"].median()

print(media_sono)
print(mediana_sono)
media_bebidas = dados["Quantas bebidas açucaradas (refrigerantes, sucos de caixinha ou energéticos) você consome em uma semana?"].mean()
mediana_bebidas = dados["Quantas bebidas açucaradas (refrigerantes, sucos de caixinha ou energéticos) você consome em uma semana?"].median()

print(media_bebidas)
print(mediana_bebidas)
