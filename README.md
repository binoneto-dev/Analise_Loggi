# Análise Exploratória de Hubs Logísticos - Distrito Federal

Este caderno apresenta uma **análise exploratória detalhada dos hubs de entrega** da Loggi no Distrito Federal, com foco na localização dos hubs, distribuição das entregas e impacto no custo-benefício logístico.

---

## Objetivo

- Entender a **distribuição geográfica dos hubs** no Distrito Federal.
- Avaliar a **densidade de entregas em torno de cada hub**.
- Identificar como a **proximidade dos hubs afeta a eficiência operacional e o custo-benefício**.

---

## Dados Utilizados

O projeto utiliza os seguintes dados:

- Informações de **hubs** (`hub_lng`, `hub_lat`, `hub_city`, `hub_suburb`).
- Dados de **entregas** (`delivery_size`, `delivery_lng`, `delivery_lat`).
- Relação entre **hubs e regiões** (`region`) para análise de concentração de entregas.

---

## Análises Realizadas

1. **Enriquecimento dos dados geográficos**

   - Reverse geocoding para obter cidade e bairro de cada hub.
   - Padronização dos nomes das regiões e sub-regiões.

2. **Distribuição de entregas**

   - Contagem e análise da quantidade de entregas por hub.
   - Avaliação do tamanho das entregas e capacidade dos veículos.

3. **Mapas de calor e densidade**

   - Visualização da concentração de hubs no Distrito Federal.
   - Análise de densidade de entregas próximas aos hubs, destacando áreas de maior demanda.

4. **Impacto das distâncias no custo-benefício**
   - Avaliação de como a proximidade ou dispersão das entregas afeta a eficiência logística.
   - Insights sobre a necessidade de roteirização otimizada e possíveis hubs satélites.

---

## Conclusão

A análise exploratória dos hubs logísticos da Loggi no Distrito Federal revela padrões claros sobre a **distribuição das entregas e a eficiência operacional**:

- Hubs localizados em regiões centrais, como **Taguatinga Centro** e **Asa Sul**, apresentam alta densidade de entregas em torno de seus centros.
- Essa concentração permite otimizar rotas, reduzir o tempo médio por entrega e maximizar a utilização da capacidade dos veículos.

- Hubs situados em áreas mais distantes, como **Vila Dnocs em Sobradinho**, têm entregas dispersas, o que aumenta a quilometragem percorrida por veículo, eleva o consumo de combustível e impacta diretamente nos custos operacionais.
- A dispersão geográfica dessas entregas também aumenta a complexidade da roteirização, exigindo maior planejamento logístico.

- A proximidade média entre o hub e os pontos de entrega é determinante para o custo-benefício da operação.
- Quanto mais próximas as entregas do hub, menor a necessidade de veículos adicionais e menor o tempo de transporte, permitindo atender mais clientes com menos recursos.

- Criar **hubs satélites ou pontos de apoio** em regiões de alta demanda periférica pode reduzir distâncias médias e custos logísticos.
- Ajustar a **alocação de frota e roteiros dinâmicos** considerando a densidade de entregas pode aumentar significativamente a eficiência operacional.
- Investir em **análise contínua de dados geográficos** permite identificar mudanças na demanda e realocar recursos de forma proativa.

**Resumo estratégico:**  
A localização e a distribuição dos hubs são fatores críticos para a Loggi no Distrito Federal. Hubs centrais proporcionam alta eficiência, enquanto hubs periféricos exigem soluções logísticas inteligentes para reduzir custos. A integração de dados geográficos, análise de densidade de entregas e planejamento de rotas permite decisões estratégicas que **maximizam o custo-benefício, aumentam a capacidade de atendimento e garantem maior satisfação do cliente**.
