# Projeto-DIO
Descrição do assunto de interesse escolhido para o meu caderno temático no NotebookLM

## Contexto e Objetivos
Este repositório foi criado para servir como um ecossistema de aprendizado ativo e contínuo em Python, com foco especial em manipulação de dados, automação e boas práticas de engenharia de software. Em um cenário tecnológico dinâmico, o domínio de Python vai além da sintaxe: exige a capacidade de aprender a aprender, adaptar-se a novas bibliotecas e documentar processos de forma clara e replicável.

### Objetivos Principais
Consolidação de Conhecimento: Criar uma base de referência sólida sobre estruturas de dados, manipulação com Pandas e lógica algorítmica.

Mentalidade de Engenharia: Documentar não apenas o código final, mas o processo de tomada de decisão, testes de mesa (dry runs) e resolução de problemas.

Repositório Vivo: Servir como um guia de consulta rápida para acelerar o desenvolvimento de projetos futuros.

## Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
O desenvolvimento deste guia envolveu uma colaboração estratégica com IA. Abaixo está o registro das iterações, falhas e ajustes de rota — as "cicatrizes" que geraram os melhores resultados.

### 1. Primeira Tentativa: O Prompt Genérico (Resultado Superficial)
Prompt Testado: "Me dá um resumo sobre o que aprender em Python para dados."

Resposta Obtida: Uma lista genérica contendo "Variáveis, Loops, Pandas e Gráficos", sem profundidade teórica ou exemplos práticos.

Dificuldade Encontrada: A IA tendeu ao menor denominador comum por falta de restrições e contexto sobre o nível de maturidade técnica desejado.

### 2. Segunda Tentativa: Refinamento com Contexto (Melhoria Gradual)
Prompt Testado: "Atue como um engenheiro de dados sênior. Preciso de um plano detalhado para dominar manipulação de dados com a biblioteca Pandas, focando em performance."

Resposta Obtida: O retorno melhorou drasticamente, trazendo conceitos como vetorização, uso de .loc/.iloc e tratamento de valores nulos.

Dificuldade Encontrada: O código gerado veio sem explicações textuais da lógica interna, dificultando o entendimento do fluxo de execução.

### 3. Terceira Tentativa: Engenharia de Prompt Estruturada (O "Pulo do Gato")
Prompt Testado (Vencedor): > "Explique o conceito de alinhamento de índices no Pandas. Forneça um exemplo de código curto onde dois DataFrames com índices diferentes são somados, mostre o resultado com NaN e explique como resolver isso usando o método .add(fill_value=0). Formate com markdown limpo."

Por que funcionou: O prompt especificou o conceito exato, o cenário de erro comum e a solução esperada. Isso forçou a IA a ser cirúrgica, eliminando alucinações e respostas prolixas.

## Miniguia de Estudo (Entrega Final)
### Resumos Estruturados do Assunto
#### 1. Manipulação de Dados com Pandas
O Pandas baseia-se em duas estruturas fundamentais: Series (unidimensionais) e DataFrames (bidimensionais). O grande poder da biblioteca está nas operações vetorizadas, que eliminam a necessidade de loops explicitos (for) em Python, otimizando a performance em baixo nível através de C.

Python
import pandas as pd

# Exemplo prático de criação e tratamento rápido
dados = {'Marca': ['A', 'B', 'A', 'C'], 'Vendas': [100, 150, None, 200]}
df = pd.DataFrame(dados)

# Tratamento de nulos e agregação
df['Vendas'] = df['Vendas'].fillna(0)
total_por_marca = df.groupby('Marca').sum()
print(total_por_marca)
