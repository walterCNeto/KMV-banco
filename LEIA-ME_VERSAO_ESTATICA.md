# Risco de Crédito — Visão de Mercado · versão estática

Cópia do aplicativo com os dados congelados na rodada de **15/12/2026** (origem: commit `1d75c34`).
Não há agendamento nem botão que dispare rodadas. O aplicativo só lê `saida/historico`, `saida/recalibragem` e `saida/relatorio`.
A provisão e os sinais de alerta continuam calculando sob demanda, em memória, sobre a base congelada.

## Como tornar dinâmico no banco
Pontos de entrada preservados, a serem chamados pelo orquestrador nesta ordem, seguindo só com código 0:

1. `coleta_diaria.py` (fontes de mercado, todo dia útil ao fim do dia)
2. `run_all.py` (rodada do modelo; `--relatorio` gera o PDF semanal). Código 2 indica rodada degradada, que não deve ser publicada.
3. `run_aplicacoes.py` (calibragem do spread, marcação, laudo, consistência, backtest, PLA, instrumentos)
4. `src/provisao/painel_mensal.py` (painel mensal da EDF)
5. `python src/recalibragem.py candidata --se-devida` (candidata trimestral; promoção sempre manual)

As fontes públicas devem ser trocadas pelos feeds contratados do banco, e as saídas em `saida/` pela plataforma de dados interna, conforme o documento de arquitetura-alvo. Os testes (`pytest -q`) servem de portão da esteira.
