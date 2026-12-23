# Controle Financeiro Pessoal
![Capa Controle Financeiro Pessoal](imagens/00-capa.jpeg)

Criei esse projeto numa fase da minha vida em que tudo virou de ponta cabeça e eu, sem respaldo nenhum, senti a necessidade de organizar as minhas finanças. Há muito tempo atrás eu anotava tudo em um caderno, mas chegou o momento de profissionalizar: sair do papel, separar o que é entrada e saída (inclusive o que envolve pensão) e transformar essa necessidade em análise de dados.

Ao mesmo tempo, usei esse projeto como laboratório prático de aprendizado — gostei tanto do processo que hoje ele também faz parte da minha transição de carreira para a área de dados.

## Status do Projeto

- **Fase 1 (Concluída):** Estruturação, limpeza dos dados e regras de negócio no **Excel**.
- **Fase 2 (Concluída):** Dashboard interativo no **Power BI** (Visão Geral, Comparativos e Controle de Pensão).
- **Fase 3 (Próximos passos — Em estudo):** Criação de consultas em **SQL** sobre a base tratada para aprofundar análises históricas. *(Atualmente retomando os estudos de SQL — esta etapa será adicionada ao repositório conforme avançar.)*

## 1. Excel: Antes e Depois da Limpeza

### Antes (dados brutos)
Era assim que eu lançava os dados antes de aprender boas práticas: sem saber que precisava deixar todas as células preenchidas, misturando duas informações na mesma célula e deixando células vazias.

![Excel antes da limpeza](imagens/01-excel-antes.jpeg)

### Depois (base limpa e classificada)
Base tratada com colunas padronizadas e classificação de tipo para alimentar o dashboard sem duplicidades ou distorções.

![Excel depois da limpeza](imagens/02-excel-depois.png)

## 2. Power BI: Dashboard

### Visão Geral
Aqui eu vejo de bate-pronto o retrato do mês — o que entrou e o que saiu, sem precisar ficar caçando número em aba solta. É exatamente o tipo de leitura rápida que ajuda na tomada de decisão, tanto na vida real quanto em qualquer empresa.

![Dashboard Visão Geral 2026](imagens/03-dashboard-visao-geral.png)

### Comparativos
Essa é a parte que mais me ajuda no dia a dia: comparar os meses para descobrir onde eu estou gastando demais, onde dá para economizar e em quais categorias eu preciso segurar a mão.

![Dashboard Comparativos](imagens/04-dashboard-comparativos.png)

### Controle de Pensão
Deixei separado de propósito para não misturar o que é pensão com o restante das minhas contas — assim eu sei exatamente o que entra e o que sai, mantendo clareza e rastreabilidade.

![Dashboard Pensão](imagens/05-dashboard-pensao.png)

## Próximos Passos

- Criar a pasta `sql/` com consultas em cima da base tratada.
- Documentar novas descobertas e métricas conforme a evolução dos meus estudos no SQL.