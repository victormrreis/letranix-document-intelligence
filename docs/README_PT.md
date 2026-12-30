# LETRANIX — Plataforma de Inteligência Documental

[English](../README.md) · [Demonstração de cinco minutos](DEMO.md) · [Execução](#execução) · [Testes](#testes)

**De onde veio esse valor?** Selecione o total de uma fatura ou o número de uma ordem de serviço. O LETRANIX abre a página e destaca o trecho que deu origem ao campo. Você pode conferir o valor, corrigir um erro de leitura ou apontar uma divergência antes de aprovar o registro.

O reconhecimento de texto (OCR) e a extração dos campos rodam no seu computador. **A aprovação não envia o registro.** Você escolhe quando autorizar o envio e pode testar essa etapa com a API local de demonstração.

> Projeto de portfólio com código disponível para consulta. Os documentos, nomes e valores dos exemplos são sintéticos. O projeto não concede licença de código aberto. Consulte os [direitos de distribuição](THIRD_PARTY.md).

![Relatório de inspeção digitalizado com o trecho do campo selecionado em destaque](assets/04-ocr-review.png)

## Como uma correção ajuda na próxima leitura?

Imagine que um fornecedor identifique o número da ordem de serviço como `Job reference`. Se o campo veio vazio, você pode preencher o número e aprovar o registro. O LETRANIX procura o valor no texto e pode aprender a reconhecer esse rótulo em outras ordens.

Por padrão, a regra precisa de confirmação em dois documentos distintos. Se as contradições superarem as confirmações, o sistema desativa a regra.

A [avaliação publicada](evaluation/learning.json) comparou **338 campos dos mesmos 60 documentos de texto sintéticos** antes e depois do aprendizado. Outros 60 documentos serviram para treinar o sistema e 30 para escolher o número mínimo de confirmações.

| Resultado no conjunto de teste | Só com os modelos iniciais | Após o aprendizado |
| --- | ---: | ---: |
| Campos que coincidiram exatamente com o valor esperado após a normalização | 54,4% | **95,3%** |
| Valores preenchidos em campos que deveriam ficar vazios | 0 | 0 |

O teste mede a extração de campos a partir de texto. A [avaliação de OCR em imagens](evaluation/ocr-preprocessing.json) é separada.

## O que funciona

- **Central de documentos.** Importe arquivos pelo navegador ou por uma pasta de entrada. A busca consulta nomes, texto reconhecido e valores dos campos. Você pode filtrar por pendência, processar lotes, arquivar, confirmar exclusões e exportar em CSV ou JSON. A comparação por SHA-256 identifica arquivos duplicados.
- **OCR local.** O sistema aproveita o texto embutido em PDFs ou processa as páginas digitalizadas. Aceita também PNG, JPEG, TIFF com várias páginas, WebP e texto UTF-8. A fila em segundo plano mostra o progresso e permite cancelar o processamento ou retomá-lo após uma falha.
- **Extração.** Configure datas, identificadores, números, valores monetários, opções e tabelas. As regras reconhecem variações nos rótulos e valores na linha de baixo. Cada campo indica se o sistema leu o valor pelo rótulo, inferiu uma resposta ou não encontrou o dado.
- **Revisão.** Compare alternativas, edite tabelas ou sinalize inconsistências. O navegador preserva o rascunho após recarregar a página. Uma pendência sinalizada bloqueia a aprovação. O histórico registra o que foi confirmado, corrigido ou digitado. Para rejeitar ou reabrir o documento, informe o motivo.
- **Aprendizado.** Além dos rótulos, as regras tratam correções recorrentes e trocas de caracteres. Um classificador Naive Bayes aprende a identificar os tipos de documento a partir das aprovações.
- **Integrações.** A fila de envio guarda os registros no formato `letranix.record/v1` e repete tentativas após falhas temporárias. Uma chave de idempotência permite ao destino reconhecer um envio repetido. A demonstração inclui um registro local e uma API HTTP fictícia.
- **Administração.** Consulte a trilha de auditoria, ajuste configurações, faça backups e restaure o espaço de trabalho. As migrações do banco são versionadas. O aplicativo Tauri 2 gerencia o serviço local.

## Execução

O ambiente testado usa Windows, Python 3.12 e Node.js 24. Para abrir a versão web local, execute os comandos abaixo na raiz do projeto pelo PowerShell.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
npm ci; npm run build
.\.venv\Scripts\python.exe -m letranix demo
.\.venv\Scripts\python.exe -m letranix serve --with-destination
```

Abra [http://127.0.0.1:8795](http://127.0.0.1:8795). Em **Documents**, selecione `inspection-report.png` e clique em um campo para conferir o trecho destacado. O [guia de instalação](GETTING_STARTED.md) explica como testar a entrega pela API e iniciar o aplicativo desktop com Rust e WebView2.

## Testes

A [validação local no Windows 11](VALIDATION.md) registrou **75 testes de backend e 3 testes de ponta a ponta no navegador aprovados**. A cobertura inclui OCR offline, integração HTTP, migração e restauração de backup. A [matriz de funcionalidades](CAPABILITIES.md) detalha a cobertura de cada recurso.

Com o ambiente virtual ativo, execute `python -m pytest -q` para o backend e `python -m letranix evaluate` para reproduzir a avaliação do aprendizado. Para os testes de navegador, instale o Chromium com `npx playwright install chromium` e execute `npm run test:e2e`.

## Limitações

- O OCR pode omitir espaços em textos grandes. A avaliação do pré-processamento usou dez imagens sintéticas e não incluiu escrita à mão.
- Os resultados de aprendizado foram medidos em documentos sintéticos. O desempenho em outros modelos de documento ainda precisa ser avaliado.
- O espaço de trabalho aceita um usuário e um processo por vez. Os dados ficam sem criptografia em disco e os arquivos são processados sem isolamento. Consulte as [limitações de segurança](SECURITY.md).
- O aplicativo desktop depende do `.venv` do projeto. A distribuição de binários está bloqueada por um aviso sobre uma dependência de compilação em Rust. Não há instalador publicado.
