[readme_assimetria_setorial_no_repasse_cambial.md](https://github.com/user-attachments/files/36113566/readme_assimetria_setorial_no_repasse_cambial.md)
# Assimetria Setorial no Repasse Cambial (ERPT): Dinâmica entre Taxa de Câmbio e Inflação Desagregada no Brasil (2015–2024)

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Statsmodels](https://img.shields.io/badge/Statsmodels-HAC%20%7C%20ARDL-orange.svg)](https://www.statsmodels.org/)
[![Data Source](https://img.shields.io/badge/Dados-SGS%20%2F%20BCB-green.svg)](https://www3.bcb.gov.br/sgspub/)
[![Status](https://img.shields.io/badge/Status-Concluído-brightgreen.svg)]()

Repositório oficial de dados, código econométrico e manuscrito acadêmico do estudo sobre **assimetria setorial e direcional no repasse cambial (*Exchange Rate Pass-Through — ERPT*)** para os preços ao consumidor no Brasil entre **janeiro de 2015 e dezembro de 2024** ($N = 120$ meses), contrastando os segmentos de **bens comercializáveis** e **bens não comercializáveis** do IPCA.

---

## Sumário
- [Visão Geral da Pesquisa](#visão-geral-da-pesquisa)
- [Principais Resultados Empíricos](#principais-resultados-empíricos)
- [Estrutura do Repositório](#estrutura-do-repositório)
- [Base de Dados e Variáveis (SGS/BCB)](#base-de-dados-e-variáveis-sgsbcb)
- [Metodologia Econométrica](#metodologia-econométrica)
- [Como Reproduzir os Resultados](#como-reproduzir-os-resultados)
- [Transparência no Uso de IA Generativa](#transparência-no-uso-de-ia-generativa)
- [Como Citar](#como-citar)

---

## Visão Geral da Pesquisa

Análises baseadas exclusivamente no índice cheio do IPCA frequentemente mascaram heterogeneidades setoriais relevantes na transmissão de choques cambiais. Este projeto responde à seguinte pergunta de pesquisa:

> *As variações da taxa de câmbio nominal apresentam assimetria setorial (comercializáveis vs. não comercializáveis) e direcional (depreciações vs. apreciações) na dinâmica inflacionária brasileira entre 2015 e 2024, e essa estrutura melhora a capacidade preditiva fora da amostra?*

### Contribuições Principais
1. **Assimetria Setorial sob Simetria Funcional:** Estimação paralela de cinco especificações dinâmicas (`ARDL/DL`) com matriz de covariância robusta à heterocedasticidade e autocorrelação (**HAC de Newey-West**).
2. **Isolamento de Choques Externos e Domésticos:** Controle explícito pelo Índice de Commodities Brasil (**IC-Br**) e pelo Índice de Atividade Econômica do Banco Central (**IBC-Br dessazonalizado**), evitando confundir choques globais de oferta com repasse cambial puro.
3. **Assimetria Direcional e Quebra Estrutural:** Decomposição entre episódios de depreciação ($\Delta e_t^+$) e apreciação ($\Delta e_t^-$) cambial, além de testes de mudança de regime no período pós-2020.
4. **Rigor Inferencial e Validação *Out-of-Sample*:** Mitigação de risco de comparações múltiplas via definição *a priori* do **Modelo 3** como especificação principal, bateria de 4 testes de robustez e previsão recursiva direta (`2022:01–2024:12`) avaliada pelo teste de **Diebold-Mariano** com correção de amostras finitas.

---

## Principais Resultados Empíricos

* **Assimetria Setorial Confirmada:**
  * **Bens Comercializáveis (`SGS 4447`):** Apresentam transmissão cambial positiva, rápida e estatisticamente significante na primeira defasagem no modelo principal ($\beta_1 = 0{,}0232$; $p = 0{,}0318$). No horizonte estendido de 6 defasagens (Modelo 2), o repasse acumulado atinge $\sum \beta = 0{,}0346$ ($p = 0{,}0500$), com multiplicador de longo prazo de $0{,}0862$ e significância conjunta pelo teste de Wald ($W = 18{,}6703$; $p = 0{,}0093$).
  * **Bens Não Comercializáveis (`SGS 4448`):** Não apresentam repasse cambial positivo direto ($\sum \beta = -0{,}0289$; $p = 0{,}1445$ no Modelo 3), sendo governados fundamentalmente por elevada inércia inflacionária ($\gamma = 0{,}4460$ a $0{,}4576$) e rigidez contratual/salarial.
* **Simetria Direcional:** O teste de Wald para igualdade dos efeitos acumulados de depreciações e apreciações ($\sum \beta_k^+ = \sum \beta_k^-$) não rejeita a hipótese nula de simetria nem para comercializáveis ($W = 1{,}8121$; $p = 0{,}1783$) nem para não comercializáveis ($W = 0{,}0315$; $p = 0{,}8592$).
* **Estabilidade e Robustez:** Os resultados permanecem invariantes à alteração da largura de banda HAC (`maxlags` = 2, 4 e 6), à inclusão de *dummy* para o choque inicial da pandemia (`2020:03–2020:05`) e ao controle pela taxa Selic defasada (`t-1`).
* **Validação Fora da Amostra (`2022:01–2024:12`, $N_{\text{test}} = 36$):**
  * O Modelo 3 supera estatisticamente o Passeio Aleatório (*Random Walk*) em $h = 3$ meses tanto para comercializáveis ($\text{DM} = -2{,}0416$; $p = 0{,}0495$) quanto para não comercializáveis ($\text{DM} = -3{,}2354$; $p = 0{,}0028$).
  * Frente ao *benchmark* autorregressivo $\text{AR}(1)$, o Modelo 3 reduz o RMSE em $4{,}27\%$ nos comercializáveis para $h = 3$ meses ($\text{RMSE Relativo} = 0{,}9573$), embora sem diferença estatisticamente significante no teste de Diebold-Mariano ($p > 0{,}21$), em linha com o resultado clássico de Meese e Rogoff (1983).

---

## Estrutura do Repositório

```text
├── base_dados_pass_through_sgs (1).csv                                     # Base consolidada (2015:01–2024:12, N=120, 30 colunas)
├── etapa2_analise_modelagem_erpt_revisado.ipynb                            # Notebook Etapa 2: Coleta SGS, EDA, ADF/KPSS, CCF e estimações iniciais
├── etapa2_analise_modelagem_erpt com considerações para trab final.ipynb   # Versão intermediária com notas de desenvolvimento
├── etapa3_resultados_robustez_oos.ipynb                                    # Notebook Etapa 3: Tabelas finais, diagnósticos, robustez e Diebold-Mariano
├── draft_artigo_erpt_abnt_imrad.docx                                       # Versão inicial do manuscrito (formato ABNT / IMRaD)
├── draft_artigo_erpt_abnt_imrad-v2.docx                                    # Versão final consolidada do artigo científico (Word)
├── draft_artigo_erpt_abnt_imrad-v2.docx.pdf                                # Versão final consolidada do artigo científico (PDF)
└── README.md                                                               # Documentação completa do projeto
```

---

## Base de Dados e Variáveis (SGS/BCB)

Todas as séries possuem frequência mensal, cobrindo o período de **janeiro de 2015 a dezembro de 2024** ($N = 120$ observações analíticas, com dezembro de 2014 utilizado para cálculo das variações iniciais), extraídas diretamente da API pública do Sistema Gerenciador de Séries Temporais do Banco Central do Brasil (**SGS/BCB**).

| Variável | Código SGS | Descrição Original | Transformação | Papel no Modelo |
| :--- | :---: | :--- | :--- | :--- |
| `ipca_com` | `4447` | IPCA - Bens comercializáveis (% a.m.) | Em nível (% a.m.) | Dependente (Setor 1) |
| `ipca_ncom` | `4448` | IPCA - Bens não comercializáveis (% a.m.) | Em nível (% a.m.) | Dependente (Setor 2) |
| `var_cambio` | `3697` | Taxa de câmbio nominal média (R$/US$) | Variação % mensal ($\Delta e_t$) | Explicativa Principal |
| `var_ic_br` | `27574` | Índice de Commodities - Brasil (IC-Br) | Variação % mensal | Controle de Oferta Externa |
| `var_ibc_br` | `24364` | Índice de Atividade Econômica (IBC-Br SA) | Variação % mensal | Controle de Demanda |
| `selic_mes` | `4390` | Taxa Selic acumulada no mês (% a.m.) | Defasada ($t-1$) | Controle de Robustez |
| `dummy_pos2020` | Construída | Indicadora de regime pós-pandemia | $1$ se $t \ge \text{2020:01}$; $0$ c.c. | Quebra Estrutural |
| `dummy_covid_choque` | Construída | Indicadora de choque agudo COVID-19 | $1$ em `2020:03–2020:05`; $0$ c.c. | Controle de *Outliers* |

> **Nota sobre estacionariedade:** Os testes conjuntos **ADF** e **KPSS** confirmam que todas as séries analíticas são estacionárias em nível, $I(0)$, assegurando inferência assintótica livre de regressão espúria.

---

## Metodologia Econométrica

Para cada grupo setorial $i \in \{\text{Com}, \text{NCom}\}$, estimam-se cinco especificações dinâmicas com erros-padrão robustos **HAC (Newey-West, `maxlags = 4`)**:

1. **Modelo 1 (Base Curto Prazo, $L=3$):**
   $$\pi_{i,t} = \alpha + \sum_{k=0}^{3} \beta_k \Delta e_{t-k} + \gamma \pi_{i,t-1} + \varepsilon_{i,t}$$

2. **Modelo 2 (Base Longo Prazo, $L=6$):**
   $$\pi_{i,t} = \alpha + \sum_{k=0}^{6} \beta_k \Delta e_{t-k} + \gamma \pi_{i,t-1} + \varepsilon_{i,t}$$

3. **Modelo 3 (Especificação Principal com Controles Macroeconômicos):**
   $$\pi_{i,t} = \alpha + \sum_{k=0}^{3} \beta_k \Delta e_{t-k} + \gamma \pi_{i,t-1} + \delta_1 \Delta \text{IC-Br}_t + \delta_2 \Delta \text{IBC-Br}_t + \varepsilon_{i,t}$$

4. **Modelo 4 (Quebra Estrutural Pós-2020):**
   $$\pi_{i,t} = \alpha + \sum_{k=0}^{3} \beta_k \Delta e_{t-k} + \theta D_{2020+} + \sum_{k=0}^{3} \phi_k (D_{2020+} \times \Delta e_{t-k}) + \gamma \pi_{i,t-1} + \varepsilon_{i,t}$$

5. **Modelo 5 (Extensão de Assimetria Direcional):**
   $$\pi_{i,t} = \alpha + \sum_{k=0}^{3} \beta_k^+ \Delta e_{t-k}^+ + \sum_{k=0}^{3} \beta_k^- \Delta e_{t-k}^- + \gamma \pi_{i,t-1} + \delta_1 \Delta \text{IC-Br}_t + \delta_2 \Delta \text{IBC-Br}_t + \varepsilon_{i,t}$$
   onde $\Delta e_t^+ = \max(\Delta e_t, 0)$ e $\Delta e_t^- = \min(\Delta e_t, 0)$.

---

## Como Reproduzir os Resultados

### 1. Pré-requisitos e Instalação
Certifique-se de ter o **Python 3.10+** instalado e instale as dependências necessárias:

```bash
pip install numpy pandas scipy statsmodels matplotlib seaborn requests jupyter
```

### 2. Execução dos Notebooks
1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/assimetria-repasse-cambial-brasil.git
   cd assimetria-repasse-cambial-brasil
   ```
2. Inicie o Jupyter Notebook ou JupyterLab:
   ```bash
   jupyter notebook
   ```
3. Execute **`etapa3_resultados_robustez_oos.ipynb`** (que realiza automaticamente a extração atualizada via API do SGS/BCB, gera todas as 8 tabelas do artigo, executa os diagnósticos de resíduos, os testes de robustez e a validação *out-of-sample* com o teste de Diebold-Mariano).
   * *Nota:* Caso esteja sem acesso à internet para consultar a API do Banco Central, o arquivo `base_dados_pass_through_sgs (1).csv` contém exatamente o *dataset* processado utilizado nas estimações.

---

## Transparência no Uso de IA Generativa

Em conformidade com as diretrizes de integridade científica e boas práticas editoriais (detalhadas no **Apêndice A** do manuscrito), ferramentas de Inteligência Artificial generativa foram empregadas exclusivamente como apoio técnico auxiliar (estruturação modular de código Python, revisão textual e organização bibliográfica). Todos os dados provêm exclusivamente de fontes oficiais do Banco Central do Brasil (SGS/BCB), e todas as estimações e argumentos econômicos foram integralmente auditados e validados pelo autor.

---

## Como Citar

Se você utilizar este código, a base de dados ou os resultados desta pesquisa, por favor cite:

```bibtex
@article{erpt_setorial_brasil_2026,
  title   = {Assimetria Setorial no Repasse Cambial: Assunções Dinâmicas entre Taxa de Câmbio e Inflação Desagregada (Comercializáveis vs. Não Comercializáveis) no Brasil (2015–2024)},
  author  = {Almeida, Maycol Adães Martins de},
  year    = {2026},
  note    = {Trabalho de Pesquisa em Ciências Econômicas — Universidade Federal de Juiz de Fora (UFJF)}
}
```
