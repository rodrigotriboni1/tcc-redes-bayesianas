# Arquitetura

Como os scripts do experimento se encaixam e que arquivos trocam entre si.

## 1. Visão geral

O sistema não tem frontend, backend nem banco de dados. São scripts Python que leem CSV e gravam tabelas e figuras em `resultados/`. A ideia central do trabalho é separar duas coisas: **estimar o risco** (rede bayesiana) e **escolher a ação** (utilidade esperada).

```mermaid
flowchart LR
    D[(dev.csv<br/>800 casos)] --> M[modelos.py<br/>estima o risco p]
    M -->|p_ruim| U[decisao.py<br/>utilidade esperada]
    C[/config/utilidade.json<br/>matriz U/] --> U
    U --> A{{ação:<br/>aprovar, rejeitar<br/>ou análise manual}}
```

## 2. Scripts e arquivos trocados

São sete scripts: `preparar_sgc.py`, `modelos.py`, `avaliar.py`, `decisao.py`, `sensibilidade.py`, `demo.py` e `test_decisao.py`. À parte, `auditoria_independente.py` refaz as contas sem as bibliotecas do experimento. Cada seta é um arquivo em disco; nenhum modelo é salvo (sem `pickle` nem `joblib`).

```mermaid
flowchart TD
    BR[(dados/brutos)] --> PS[preparar_sgc.py]
    PS --> SGC[(sgc.csv)]
    PS --> DEV[(dev.csv)]
    PS --> TESTE[(teste.csv)]

    DEV --> MOD[modelos.py]
    MOD --> PRED[predicoes_dev.csv]
    MOD --> OCU[predicoes_dev_oculta.csv]
    MOD --> CORTES[cortes.json]

    PRED --> AV[avaliar.py]
    OCU --> AV
    AV --> MET[metricas_dev.csv<br/>calibracao_dev.png<br/>evidencia_incompleta.csv]

    PRED --> DEC[decisao.py]
    UTIL[/config/utilidade.json/] --> DEC
    DEC --> POL[politicas_dev.csv<br/>resumo_politicas_dev.csv]
    TDEC[test_decisao.py] -. confere a conta .-> DEC

    UTIL --> SENS[sensibilidade.py]
    SENS --> SCSV[sensibilidade.csv<br/>sensibilidade.png]

    DEV --> DEMO[demo.py]
    CORTES --> DEMO
    UTIL --> DEMO
    DEMO --> TERM[/texto no terminal/]

    DEV --> SELM[modelos.py --selecao]
    SELM --> PSEL[predicoes_selecao.csv<br/>selecao_escolha.csv]
    PSEL --> SELA[avaliar.py --selecao]
    SELA --> SELD[selecao_dev.csv]
    PSEL -. config dev .-> FINAL

    TESTE -. uma única vez .-> FINAL[modelos.py --final]
```

Regras que o desenho impõe:

- `avaliar.py` nunca treina; só lê predições.
- `demo.py` treina de novo ao abrir, nas 4 partições que não contêm o caso pedido, para mostrar o mesmo risco de `predicoes_dev.csv`.
- O único arquivo de dados que o código lê é `dev.csv`. `teste.csv`, `sgc.csv` e `dados/brutos/` só são tocados por `preparar_sgc.py`.
- O estudo de seleção (`--selecao`) é secundário: usa só o dev, grava `predicoes_selecao.csv`, `selecao_dev.csv` e `selecao_escolha.csv`. O `modelos.py --final` lê a configuração da linha `dev` de `selecao_escolha.csv` e grava `p_sel`; `avaliar.py --final` e `decisao.py --final` tratam `sel` como modelo secundário.
- O teste final (linha pontilhada) já foi executado, uma única vez; ver [decisoes.md](decisoes.md), seção 1.

## 3. Dentro de `modelos.py`

```mermaid
flowchart TD
    DEV[(dev.csv)] --> SPLIT[5 partições estratificadas<br/>semente 2026]
    SPLIT --> LOOP{para cada partição}
    LOOP --> DISC[cortes por tercis<br/>aprendidos só no treino]
    DISC --> NB[Naive Bayes<br/>rede em estrela]
    DISC --> TAN[TAN<br/>TreeSearch]
    LOOP --> LR[Regressão logística<br/>variáveis contínuas brutas]
    NB --> FIT[fit com prior BDeu<br/>tamanho equivalente 5]
    TAN --> FIT
    FIT --> INF[predict_probability]
    LR --> P
    INF --> P[p_nb, p_tan, p_logreg<br/>probabilidade de RUIM]
    P --> OUT[predicoes_dev.csv<br/>800 linhas]
```

Pontos a lembrar:

- `kredit`: 0 = ruim, 1 = bom. A classe positiva é **ruim**; toda coluna `p_*` é probabilidade de ruim.
- A discretização em 3 faixas vale só para as redes. A regressão logística recebe as 3 contínuas (`laufzeit`, `hoehe`, `alter`) sem faixas.
- Os cortes são aprendidos no treino de cada partição, para o teste da partição não vazar na discretização.
- `record_id` sai antes de qualquer chamada ao `pgmpy`.

## 4. Camada de decisão

A rede entrega `p`, a probabilidade de o crédito ser ruim. A camada de decisão calcula a utilidade esperada de cada ação e escolhe a maior.

```mermaid
flowchart LR
    P[p = P ruim] --> UEA["UE aprovar<br/>(1-p)·100 + p·(-400)"]
    P --> UER["UE rejeitar<br/>0"]
    P --> UEM["UE análise manual<br/>(1-p)·(100-c) + p·(-c)"]
    UEA --> MAX{maior UE}
    UER --> MAX
    UEM --> MAX
    MAX --> ACAO[ação recomendada]
```

Os valores da matriz vêm de `config/utilidade.json`; os números acima são os da matriz demonstrativa e não ficam escritos no código. Empate (tolerância 1e-9): análise manual, depois rejeitar, depois aprovar.

Como cada UE é uma reta em `p`, a política equivale a limiares sobre `p`. A contribuição do trabalho é **derivar esses limiares dos custos de forma explícita** e medir a calibração das probabilidades (que a política exige probabilidade calibrada vem da literatura). A tabela 2×2 compara uma política de três ações por utilidade esperada com um corte 0,5 de duas ações; é descritiva, e a diferença mistura modelo, representação e conjunto de ações.

## 5. Ordem de execução do experimento

```mermaid
flowchart LR
    P1[divisão] --> P3[predições dev]
    P3 --> P4[métricas]
    P3 --> P5[evidência incompleta]
    P3 --> P6[decisão]
    P6 --> P7[sensibilidade]
    P3 --> P8[demo]
    P3 --> P9S[seleção<br/>secundário]
    P9S --> P10
    P4 --> P10
    P6 --> P10[teste final<br/>uma única vez]
```
