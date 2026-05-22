# Kung_Fu_Pandas
### Kung Fu Pandas, O Templo sagrado das Análises



Arquitetura do Projeto "Kung Fu Pandas"
### Os "Do de Data" (os caminhos do conhecimento)

A estrutura do repositório:


        kung-fu-pandas/
        ├── .github/workflows/   # CI/CD para deploy automático
        ├── docs/                # Conteúdo das lições (Markdown)
        │   ├── index.md         # O Templo (Home)
        │   ├── faixa-branca.md  # Fundamentos (Series & DataFrames)
        │   ├── faixa-azul.md    # Manipulação e Filtros
        │   └── faixa-preta.md   # MLOps, Performance e Otimização
        ├── src/                 # Scripts Python e laboratórios práticos
        ├── mkdocs.yml           # Configuração do visual do site
        └── README.md            # Portão de entrada do repositório

---

### 🥋 A Grade Curricular (Os Cintos do Conhecimento)
Podemos dividir o aprendizado baseado no infográfico em níveis de maestria em Kung Fu:

⚪ Faixa Branca: O Despertar do Dragão (Básico)
A Filosofia do Pandas: O que são Series (unidimensionais) e DataFrames (bidimensionais).

Leitura de Manuscritos: Importando dados de portais sagrados (pd.read_csv, pd.read_parquet).

Inspeção Ocular: df.head(), df.info() e df.describe().

🔵 Faixa Azul: A Fluidez da Água (Intermediário)
Golpes de Seleção: Dominando as técnicas de fatiamento com .loc[] e .iloc[].

Purificação de Dados: Tratamento de valores ausentes (.fillna(), .dropna()).

Mudança de Forma: Renomear colunas, alterar tipos de dados (pd.to_datetime) e ordenar registros.

⚫ Faixa Preta: O Mestre dos Dados (Avançado)
Combinação de Estilos: Agregações complexas com .groupby() e .agg().

Técnicas Secretas (Vetorização): Substituir o lento .apply(lambda) por operações nativas vetorizadas ou expressões otimizadas.

Alta Performance: Quando a massa de dados cresce, como monitorar o uso de memória do DataFrame e preparar o terreno para ferramentas de alto desempenho.
