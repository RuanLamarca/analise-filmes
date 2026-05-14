# 🎬 Análise Exploratória de Filmes

## 📌 Sobre o projeto
Análise exploratória de um dataset com mais de 4.000 filmes do TMDB (The Movie Database),
buscando entender padrões de popularidade, notas e lançamentos ao longo dos anos.

Projeto desenvolvido como parte do meu portfólio de Data Science.

## 🔍 Perguntas respondidas
- Quais são os filmes mais bem avaliados de todos os tempos?
- Como evoluiu a quantidade de lançamentos ao longo dos anos?
- Filmes com maior orçamento têm melhores notas?

## 📊 Principais descobertas
- O filme mais bem avaliado é **The Shawshank Redemption**
- O ano com mais lançamentos foi **2014**
- A média geral de notas é **6.42**
- O filme com maior orçamento foi **Pirates of the Caribbean: On Stranger Tides**
- Orçamento alto **não garante** boa avaliação

## 📈 Visualizações
### Top 10 Filmes Mais Bem Avaliados
![Top 10](images/top10_filmes.png)

### Lançamentos por Ano
![Lançamentos](images/lancamentos_por_ano.png)

### Orçamento vs Nota
![Orçamento vs Nota](images/orcamento_vs_nota.png)

## 🛠️ Tecnologias utilizadas
- Python 3.12
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## ▶️ Como rodar o projeto
1. Clone o repositório
```bash
   git clone https://github.com/SEU_USUARIO/analise-filmes.git
```
2. Crie e ative o ambiente virtual
```bash
   python -m venv venv
   venv\Scripts\activate.bat
```
3. Instale as dependências
```bash
   pip install pandas matplotlib seaborn notebook ipykernel
```
4. Abra o notebook
```bash
   jupyter notebook notebooks/exploracao.ipynb
```

## 📁 Estrutura do projeto
analise-filmes/
├── data/
│   └── tmdb_5000_movies.csv
├── images/
│   ├── top10_filmes.png
│   ├── lancamentos_por_ano.png
│   └── orcamento_vs_nota.png
├── notebooks/
│   └── exploracao.ipynb
└── README.md

## 👤 Autor
Feito por **Ruan Lamarca** como parte do portfólio para estágio em Data Science.
