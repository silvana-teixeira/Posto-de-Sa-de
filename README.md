# 🏥 Otimização de Fluxo e Tempo de Espera (Pronto-Socorro & Triagem de Manchester)

---

## 📌 Objetivos do Projeto

* **Unificação e Engenharia de Atributos**: Cruzamento de históricos clínicos e cadastrais para consolidação de uma base única de inteligência em saúde.
* **Auditoria de Qualidade de Dados (Data Quality)**: Detecção e diagnóstico de anomalias temporais de cadastro.
* **Análise Estatística Avançada**: Avaliação da eficácia da classificação de risco contra métricas globais e setoriais de tempo de espera.
* **Visualização de Dados Dinâmica**: Geração de gráficos interativos para auxiliar gestores hospitalares na tomada de decisão estratégica.

---

## 💻 Arquitetura e Engenharia de Dados

A solução unifica duas fontes primárias através da chave `paciente_id`:
1. **`pacientes.csv`**: Cadastro demográfico (ID, nome fictício, data de nascimento, sexo, bairro de residência e tipo de convênio).
2. **`atendimentos.csv`**: Dados transacionais de atendimento (ID, carimbo de chegada, sintoma principal, cor da triagem, tempo de espera, profissional e desfecho).

### 🔧 Principais Transformações:
* **Conversão Temporal**: Normalização de variáveis de data para formato nativo datetime.
* **Cálculo de Idade Real**: Implementação matemática exata da idade do paciente com base na data do evento de atendimento:
  $$\\text{Idade} = \\frac{\\text{Data do Atendimento} - \\text{Data de Nascimento}}{365.25}$$

---

## ⚠️ Descoberta de Inconsistência (*Data Quality*)

Durante o processo de exploração de dados, foi descoberto um bug na geração do dataset:
* **Sintoma**: Existência de pacientes com idades negativas no momento do atendimento.
* **Causa Raiz**: O script de simulação original gerou aleatoriamente datas de nascimento estendendo-se até o ano de **2026** (para simular bebês). No entanto, o histórico de atendimentos transcorreu a partir de **janeiro de 2025**, ocasionando inconsistências onde o atendimento cronologicamente antecedia o nascimento.

---

## 📊 Análise Estatística & Principais Insights

### 🚨 A "Armadilha" da Média Geral
Analisar a performance do pronto-socorro utilizando apenas a média global de tempo de espera (**63.40 minutos**, com desvio padrão de **51.79 minutos**) sugeriria um cenário caótico e ineficiente. Entretanto, ao segmentar o tempo de espera pelo **Nível de Triagem de Manchester**, constatamos uma alta eficiência clínica de priorização:

| Nível de Triagem | Tempo Médio de Espera | Desvio Padrão | Classificação Clínica |
| :--- | :--- | :--- | :--- |
| **🔴 Vermelho** | **1.73 min** | ± 2.66 min | Emergência (Imediato) |
| **🟠 Laranja** | **8.06 min** | ± 6.70 min | Muito Urgente |
| **🟡 Amarelo** | **34.64 min** | ± 16.78 min | Urgente |
| **🟢 Verde** | **69.62 min** | ± 29.34 min | Pouco Urgente |
| **🔵 Azul** | **149.47 min** | ± 57.38 min | Não Urgente |

> **Insight de Gestão**: O hospital atende com excelência e rigor o protocolo de Manchester para casos graves (Vermelho e Laranja). A média geral de 63 minutos é artificialmente inflada pelos tempos de espera controlados e seguros das classificações Verde e Azul (casos não urgentes, elegíveis para atendimento ambulatorial).

### ⚖️ Equidade de Atendimento
A análise estatística agrupada revelou que os tempos médios de atendimento permanecem homogêneos entre beneficiários do **SUS, Convênios e Particular**, comprovando a integridade e isenção ética na triagem de risco.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3.10+**
* **Pandas** - Processamento e manipulação de Big Data de saúde.
* **Plotly Express** - Gráficos estatísticos interativos de alta fidelidade (Boxplots tridimensionais/interativos).
* **Matplotlib** - Estudos de distribuição de frequências populacionais.
"""

# Salva o conteúdo no arquivo README.md localmente na raiz do Colab
