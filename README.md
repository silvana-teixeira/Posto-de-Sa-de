# 🏥 Otimização de Fluxo Hospitalar e Análise do Tempo de Espera (Triagem de Manchester)

Este projeto apresenta uma análise estratégica e estatística de fluxos de atendimento de urgência e emergência hospitalar. O estudo correlaciona dados cadastrais de pacientes com seus respectivos tempos de espera na recepção e desfechos clínicos, utilizando como pilar o Protocolo de Classificação de Risco de Manchester.

O principal objetivo é demonstrar como o uso correto de indicadores analíticos segmentados orienta decisões de gestão em saúde mais seguras, eficientes e centradas no paciente.

---

## 📈 Resumo Executivo e Principais Descobertas

### O Perigo de Decisões Baseadas em Médias Gerais
Na gestão em saúde, a métrica de tempo médio geral de espera costuma ser utilizada como um termômetro de eficiência. No entanto, este estudo prova matematicamente que decidir o dimensionamento de um pronto-socorro com base em médias gerais pode ser um erro crítico:

1. **A Média Geral Oculta a Prioridade Clínica:** O tempo médio geral de espera na base de dados é de **63,40 minutos**, com um desvio padrão de **51,79 minutos** (indicando altíssima variabilidade). 
2. **A Realidade das Emergências:** Pacientes classificados como **Vermelho (Emergência)** têm atendimento prioritário imediato com tempo de espera médio de apenas **1,73 minutos**.
3. **A Realidade dos Casos Leves:** Pacientes classificados como **Azul (Não Urgente)** aguardam, em média, **149,47 minutos**.

Se a gestão tentar alinhar todos os atendimentos para a "média de 63 minutos", ela causará riscos graves de atraso para quem tem real urgência de vida (Vermelho/Laranja) e criará falsas promessas de rapidez para casos que legitimamente podem esperar mais (Azul/Verde).

---

## 📊 Resultados por Nível de Triagem (Protocolo de Manchester)

A análise segmentada revela uma aderência exemplar aos padrões de segurança internacionais de classificação de risco:

*   **🔴 Vermelho (Emergência):** Média de **1,73 min** | Tempo máximo de espera: **13 min**.
*   **🟠 Laranja (Muito Urgente):** Média de **8,06 min** | Tempo máximo de espera: **38 min**.
*   **🟡 Amarelo (Urgente):** Média de **34,64 min** | Tempo máximo de espera: **98 min**.
*   **🟢 Verde (Pouco Urgente):** Média de **69,62 min** | Tempo máximo de espera: **177 min**.
*   **🔵 Azul (Não Urgente):** Média de **149,47 min** | Tempo máximo de espera: **358 min**.

---

## 👥 Comportamento do Público e Convênios

*   **Distribuição de Idade:** O pronto-socorro atende a uma massa expressiva de pacientes pediátricos e jovens adultos (faixa de 0 a 10 anos e 20 a 30 anos), seguida por uma estabilização de adultos e redução gradual na quantidade de idosos.
*   **Tipologia de Pagamento (Convênios):** Os tempos de espera médios e medianos comportam-se de forma equivalente entre pacientes atendidos pelo **SUS**, por **Planos de Saúde (Convênio)** ou **Particulares**. Isso indica que a triagem respeita estritamente o critério clínico de gravidade em detrimento do aspecto financeiro do atendimento.
*   **Relação de Espera e Desfecho:** O tempo médio de espera permanece homogêneo (~63 minutos) independentemente se o desfecho final foi alta hospitalar, encaminhamento, internação ou não comparecimento, reforçando a governança clínica do protocolo inicial de risco.

---

## 🛡️ Tratamento de Qualidade de Dados (Data Quality)

Durante o ciclo analítico, foi identificada uma incongruência temporal nos dados simulados que gerava idades de pacientes negativas (como -1 e -2 anos). 

*   **Diagnóstico:** Cruzamentos aleatórios de datas de nascimento futuras (2026) com atendimentos de datas passadas (2025).
*   **Tratamento:** A anomalia foi devidamente isolada e catalogada como regra de melhoria contínua de infraestrutura de dados para novos carregamentos.

---

## 🚀 Impacto das Recomendações de Gestão

*   **Implementação de Dashboards Clínicos:** Substituição de painéis de médias gerais por visões dinâmicas segmentadas por prioridade de risco.
*   **Dimensionamento de Equipes Médicas:** Ajuste na escala de profissionais médicos e de enfermagem com base nos picos de fluxo por gravidade e idade dos pacientes (destacando a pediatria e atendimento clínico geral).
*   **Previsibilidade de Alta:** Utilização das análises de desfecho para otimização da gestão de leitos de internação do hospital.

---

## ✒️ Autor
*   Silvana Teixeira
✒️ Autor
Silvana Teixeira 
