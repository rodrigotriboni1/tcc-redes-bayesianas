# TCC: redes bayesianas e utilidade esperada

[![Reprodução](https://github.com/rodrigotriboni1/tcc-redes-bayesianas/actions/workflows/reproducao.yml/badge.svg)](https://github.com/rodrigotriboni1/tcc-redes-bayesianas/actions/workflows/reproducao.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
![pgmpy 1.1.2](https://img.shields.io/badge/pgmpy-1.1.2-blue)
[![Licença MIT](https://img.shields.io/badge/c%C3%B3digo-MIT-green)](LICENSE)

Trabalho de conclusão de curso de Rodrigo Mialichi Triboni (Engenharia de Controle e Automação, UFU).

Uma rede bayesiana estima a probabilidade de um crédito ser ruim, e uma camada de utilidade esperada escolhe a ação: aprovar, rejeitar ou encaminhar para análise manual. Os dados são o South German Credit (1000 créditos). O experimento é um conjunto de scripts Python que leem CSV e gravam tabelas e figuras, sem servidor nem banco de dados. O painel em `frontend/` só mostra os resultados já gerados.

## Em resumo

Em vez de aprovar quem fica abaixo de um corte fixo de risco, o modelo estima a probabilidade de calote e uma matriz de utilidade decide a ação. Isso gera limiares explícitos (aprovar abaixo de 0,10, rejeitar acima de 0,60, análise manual no meio) que qualquer pessoa refaz a partir da matriz.

No teste final (200 créditos, aberto uma única vez):

- **Decisão:** com o TAN, a política de três ações teve utilidade média de 17,5 contra −5,0 do corte 0,5. Diferença pareada de 22,5 (IC 95%: 9,2 a 37,2); 60 casos mudaram de ação.
- **Risco:** Naive Bayes, TAN e regressão logística ficaram a menos de 0,03 de ROC-AUC entre si (cerca de 0,71 a 0,73). Nenhum vencedor.
- **Ressalva:** a matriz é demonstrativa e a base não registra o que aconteceria nas ações não tomadas. É uma simulação metodológica, não a validação de uma política real.

![Ação escolhida por utilidade esperada em função da perda e do custo da análise](resultados/sensibilidade.png)

Como a fronteira entre aprovar, analisar e rejeitar se move quando mudam a perda de um calote e o custo da análise manual.

## O que o experimento faz

1. Divide a base em desenvolvimento (800 linhas) e teste final (200 linhas), com semente 2026.
2. Treina três modelos: Naive Bayes, TAN (ambos redes bayesianas, via `pgmpy`) e regressão logística como referência.
3. Mede discriminação (ROC-AUC, PR-AUC), erro de probabilidade (Brier) e calibração (ECE).
4. Compara três políticas de decisão por utilidade esperada, com a matriz de `config/utilidade.json`.
5. Roda o teste final uma única vez. Essa execução já foi feita; os resultados estão em `resultados/*_teste*`.

## Requisitos

- Python 3.12 ou mais novo.
- [uv](https://docs.astral.sh/uv/) (gerenciador de ambiente). Instalar: `brew install uv` (macOS) ou `curl -LsSf https://astral.sh/uv/install.sh | sh`.
- Git e Bash. Os resultados commitados foram gerados no macOS. No Linux, o fluxo roda no CI (`.github/workflows/reproducao.yml`); veja "Reproduzir em outra plataforma".

Não precisa de GPU, internet depois da instalação, nem de conta em serviço nenhum.

## Como executar

Tudo roda a partir da raiz do repositório.

**1. Clonar e instalar (cerca de 1 a 2 minutos na primeira vez)**

```bash
git clone https://github.com/rodrigotriboni1/tcc-redes-bayesianas.git
cd tcc-redes-bayesianas
uv sync --frozen
```

`--frozen` instala exatamente as versões do `uv.lock` (inclui `pgmpy` 1.1.2). Não atualize: a API do `pgmpy` mudou entre as versões 1.0 e 1.1.2.

**2. Conferir que o ambiente funciona (cerca de 1 minuto)**

```bash
uv run python codigo/modelos.py --verificar
uv run python codigo/avaliar.py --verificar
uv run python codigo/sensibilidade.py --verificar
uv run python codigo/test_decisao.py
```

Esperado: três linhas `verificar: ok` e `test_decisao: todos os testes passaram`. Nada é gravado. Um `FutureWarning` do `pgmpy` pode aparecer; é só aviso da biblioteca, ignore.

**3. Gerar os resultados de desenvolvimento, na ordem**

```bash
uv run python codigo/modelos.py                 # predições P(ruim) de cada modelo
uv run python codigo/avaliar.py                 # métricas e figura de calibração
uv run python codigo/modelos.py --ocultar       # evidência incompleta
uv run python codigo/avaliar.py --ocultar
uv run python codigo/decisao.py                 # políticas de decisão
uv run python codigo/decisao.py --calibracao    # sensibilidade das ações ao erro de calibração (dev, análise posterior ao plano)
uv run python codigo/decisao.py --analista      # q de equilíbrio do analista que erra (dev, análise posterior ao plano)
uv run python codigo/sensibilidade.py           # variação da matriz de utilidade
uv run python codigo/modelos.py --selecao       # estudo secundário de seleção
uv run python codigo/avaliar.py --selecao
```

Os arquivos saem em `resultados/`. A ordem importa: `avaliar.py` e `decisao.py` leem o que `modelos.py` gravou.

**4. Conferir que reproduziu**

```bash
git status --short resultados/
git diff --exit-code -- 'resultados/*.csv' 'resultados/*.json'
```

Saída vazia e código 0: os CSV e JSON são idênticos aos commitados (a execução é determinística na plataforma em que foram gerados, o macOS). As figuras PNG não são comparadas byte a byte. Em outra plataforma pode haver diferença nos últimos dígitos; veja "Reproduzir em outra plataforma".

**5. Tudo de uma vez**

```bash
bash factory/checks.sh
```

Confere os hashes dos dados, roda os autotestes, refaz os scripts do zero e compara com `resultados/`. Termina com "tudo certo" e código 0. Usa `shasum` e compara byte a byte, então é para o macOS; no Linux use o fluxo do CI, descrito abaixo.

## Reproduzir em outra plataforma

O workflow [`.github/workflows/reproducao.yml`](.github/workflows/reproducao.yml) roda em Linux limpo (Ubuntu, Python 3.12, `uv sync --frozen`): os autotestes, os scripts de desenvolvimento e a conferência independente. Os passos 1 a 3 acima fazem o mesmo em qualquer máquina.

A regressão logística não reproduz bit a bit entre plataformas. Nos arquivos que dependem dela, as probabilidades podem diferir na ordem de 1e-8, e as colunas em unidades de utilidade até 500 vezes isso. O workflow aceita diferença numérica de até 1e-4 em células numéricas e reprova qualquer outra diferença (texto, ação, contagem, número de linhas). Em outra plataforma, `git diff` pode mostrar essas diferenças pequenas; o que importa é que as ações e as contagens coincidam.

## Conferência independente

```bash
uv run python codigo/auditoria_independente.py
```

Refaz em NumPy, sem `pgmpy`, `scikit-learn` nem `pandas`, a divisão em 5 partições, a árvore do TAN, a estimação com prior BDeu e a inferência exata, as métricas e as ações das políticas, e compara com os arquivos de `resultados/`. Imprime a maior diferença de cada conferência e termina com código diferente de 0 se alguma passar de 1e-12 ou se uma ação ou contagem diferir. Não grava arquivo e não abre as linhas do teste. Foi escrita pelo mesmo autor, então ler o código e rodar é a conferência de quem chega de fora.

## Ver uma decisão de crédito

```bash
uv run python codigo/demo.py sgc-0000 --modelo tan
```

Imprime no terminal as variáveis do caso, P(ruim) de cada modelo, a utilidade esperada de cada ação e a ação recomendada. O `record_id` (`sgc-0000` a `sgc-0999`, só os do desenvolvimento) vem da primeira coluna de `dados/processados/dev.csv`; `--modelo` aceita `nb`, `tan` ou `logreg`. Nada é gravado.

## Teste final

Já foi executado uma única vez, em 17/11/2026, depois do congelamento do código (commit `49d77ff`). **Não rode de novo.** O `modelos.py --final` recusa sobrescrever `resultados/predicoes_teste.csv`, e os números da monografia vêm dessa execução.

## Onde está cada coisa

| Pasta | Conteúdo |
|---|---|
| `codigo/` | os scripts do experimento |
| `config/` | matriz de utilidade (`utilidade.json`) |
| `dados/` | base South German Credit e a divisão em dev e teste |
| `resultados/` | tabelas e figuras geradas, commitadas junto com o código |
| `monografia/` | texto da monografia, referências e slides da defesa |
| `frontend/` | painel web só de leitura para a defesa; mostra os resultados já gerados, sem alterar o experimento (`cd frontend && npm install && npm run build && npm run preview`) |
| `docs/` | documentação do projeto |
| `factory/`, `.claude/` | ferramentas de processo (revisão automática de PRs); não fazem parte do experimento |

## Documentos

| Para | Leia |
|---|---|
| Pergunta, algoritmos, pastas e passos | [PLANO.md](PLANO.md) |
| Passo a passo completo de reprodução | [docs/reproduzir.md](docs/reproduzir.md) |
| Como os scripts se encaixam | [docs/arquitetura.md](docs/arquitetura.md) |
| O que foi decidido, por quê e por quem | [docs/decisoes.md](docs/decisoes.md) |
| Como cada resultado será lido (escrito antes dos resultados) | [docs/plano-de-analise.md](docs/plano-de-analise.md) |
| Termos e dicionário das variáveis | [docs/glossario.md](docs/glossario.md) |
| Regras de quem escreve código aqui | [AGENTS.md](AGENTS.md) |

## Licença

| Parte | Licença |
|---|---|
| `codigo/`, `config/`, `factory/`, `frontend/`, `.claude/`, `.github/` e os arquivos da raiz, exceto `PLANO.md` | MIT, em [LICENSE](LICENSE) |
| `monografia/`, `docs/`, `resultados/` e `PLANO.md` | CC BY 4.0, em [LICENSE-docs.md](LICENSE-docs.md) |
| `dados/` | Não é do autor: mantém a licença da fonte |

Os dados são a base South German Credit (Grömping, 2019), do UCI Machine Learning Repository. Eles não são relicenciados aqui; confira a licença na página da base antes de redistribuí-los e cite a fonte.

Para citar este trabalho, use o nome do autor (Rodrigo Mialichi Triboni), o título ("TCC: redes bayesianas e utilidade esperada") e o ano (2026).

## Problemas comuns

- `uv: command not found`: instale o uv (veja Requisitos) e abra um terminal novo.
- Erro de import do `pgmpy`: o ambiente não está em 1.1.2. Rode `uv sync --frozen` de novo.
- `bash factory/checks.sh` falha por diferença em `resultados/`: algum script foi rodado com outra versão de dependência ou o arquivo foi editado. Rode `git diff resultados/` para ver qual.

Este repositório substitui os repositórios `lazylabel` e `lazylabel-v2`, que ficam como arquivo.
