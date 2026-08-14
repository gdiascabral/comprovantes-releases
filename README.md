# Comprovantes — Mais Controle · artefatos

Este repositório existe por um motivo só: **hospedar os arquivos que o app
baixa sozinho ao abrir** — o `Comprovantes.Mais.Controle.exe` e o
`codigo.zip` de cada versão.

Ele é público porque o atualizador do app faz a chamada **sem autenticação**
(`releases/latest`), e repositório privado responde 404 nela. O código-fonte,
esse sim, é privado.

Aqui não há código. As releases são publicadas automaticamente pelo CI do
repositório de código; nada é enviado à mão.

## Como voltar uma versão

Existe `travar_versao.txt`: crie o arquivo ao lado do executável com uma tag
dentro (por exemplo `v1.0.78`) e o app passa a buscar aquela versão — inclusive
para trás. Apague o arquivo para voltar a acompanhar a mais nova.
