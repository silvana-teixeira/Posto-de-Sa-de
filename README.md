# 🏥 Otimização de Fluxo e Tempo de Espera (Pronto-Socorro & Triagem de Manchester)

readme_content = """# 🏥 Análise de Fluxo de Atendimento e Triagem Hospitalar

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-Interactive-3F4F75?logo=plotly&logoColor=white)](https://plotly.com/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)](https://matplotlib.org/)

Este repositório contém o desenvolvimento de um pipeline analítico de ponta-a-ponta para o processamento, saneamento e diagnóstico de dados operacionais de uma unidade hospitalar. O projeto integra dados de cadastros de pacientes e registros de prontuários médicos para modelar gargalos de atendimento e comportamentos clínicos.

---

## 📌 Arquitetura do Projeto & Pipeline

```mermaid
graph TD
    A[pacientes.csv] --> C[Merge por paciente_id]
    B[atendimentos.csv] --> C
    C --> D[Sanitização: Tratamento de Idades Negativas]
    D --> E[Feature Engineering: Cálculo de idade_anos & hora_chegada]
    E --> F[Análise de Tendência Central & Dispersão]
    E --> G[Visualizações Interativas: Plotly & Matplotlib]
```

---

## 🎯 Insights Críticos & Descobertas Analíticas

### 1. O Paradoxo da Média Geral
* **Desafio**: A média geral do tempo de espera hospitalar está calculada em **63,40 minutos**, com um desvio padrão geral altíssimo de **51,79 minutos**.
* **Equívoco de Decisão**: Orientar decisões de escala médica ou eficiência operacional utilizando apenas esta métrica centralizada geraria catástrofes clínicas. 
* **Prova Estatística**: Ao desagregar por classificação de risco (Protocolo de Triagem de Manchester), revela-se a verdadeira eficiência e criticidade do serviço:
  * 🔴 **Vermelho (Emergência)**: Média de **1,73 minutos** (Desvio Padrão: 2,66 min) -> Atendimento quase imediato.
  * 🔵 **Azul (Não Urgente)**: Média de **149,47 minutos** (Desvio Padrão: 57,38 min) -> Baixa prioridade, gerando alta fila.

### 2. Saneamento de Dados (*Data Quality*)
* Durante o processo de consolidação de dados, foi detectado um padrão inconsistente de **663 registros com idade negativa** (mínimo de -2 anos).
* **Causa Raiz**: Dessincronização entre as regras de sorteio de datas de nascimento futuras (até 2026) e datas de atendimento ocorridas no passado (2025). 
* **Ação Executada**: Criação do subset sanitizado `df_idade_valida` isolando o erro estrutural de cadastro para garantir a integridade dos modelos estatísticos de demografia.

### 3. Análise Multivariada (Convênios e Desfechos)
* Constatou-se que o **Tipo de Convênio** (SUS, Convênio ou Particular) e o **Desfecho** (Alta, Internação, Encaminhamento) possuem distribuições de tempos de espera estatisticamente uniformes (~63 minutos), indicando que a triagem clínica prevalece rigorosamente sobre qualquer fator de pagamento no fluxo de atendimento.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **Python**: Linguagem base para manipulação matricial e lógica analítica.
* **Pandas**: Engenharia de atributos, junção de dados (`merge`), transformações de formato temporal e agregações complexas.
* **Matplotlib & Seaborn**: Geração de gráficos estáticos polidos de alta fidelidade visual (DPI 120).
* **Plotly Express & Graph Objects**: Criação de gráficos dinâmicos responsivos com eixos duplos compartilhados para monitoramento contínuo de fluxo.

---

## 📈 Visualizações Geradas

1. **Tempo de Espera por Nível de Triagem**: Gráficos de barra que comparam médias e medianas contra a linha de média global.
2. **Distribuição e Dispersão (Boxplot)**: Análise interativa da amplitude e outliers do tempo de atendimento para detecção de anomalias.
3. **Gráfico de Eixo Duplo (Volume x Tempo de Espera)**: Análise horária (0h às 23h) mapeando o volume de chegadas contra a curva de atraso de atendimento.

--- 

*Projeto desenvolvido como portfólio de excelência em análise e engenharia de dados de saúde.* 
"""

Autora: Silvana Teixeira

