# Contexto para o Claude Code

PWA estática (sem build e sem backend), em preto e verde, para um cobrador trabalhar a planilha "contratos-em-atraso" e completar o endereço dos clientes.

## Regras
- Os dados de clientes **nunca** saem do aparelho. Não adicione backend, analytics ou chamadas de rede com dados.
- Não faça commit de planilhas reais. O `.gitignore` ignora `*.xlsx`.
- Tudo fica em `index.html`, sem framework. Toda alteração precisa aumentar `CACHE` em `sw.js`.
- Cores: fundo preto `#070908` e verde `#22c55e` (pedido do usuário).

## Planilha
Aba única, cabeçalho na 1ª linha: Cliente (às vezes com prefixo `NN.NNN.NNN` de MEI), Telefone (às vezes com 8 dígitos; o app acrescenta o 9 no WhatsApp), Contrato (chave), Vendedor, Dias em atraso, Valor (formato `"R$" #,##0.00`). Cerca de 300 linhas. A data vem do nome do arquivo (`..._AAAA-MM-DD.xlsx`).

## Endereço (o requisito principal)
- Os endereços ficam em `S.end[contrato] = {v, t}` (localStorage) e sobrevivem a planilhas novas.
- `withAddresses(buf)` relê o arquivo atual, cria a coluna "Endereço" depois da última coluna (só quando existe pelo menos um endereço), preenche por contrato e regrava com SheetJS (`cellNF`/`cellStyles`).
- No PC: File System Access API (`showOpenFilePicker` + `createWritable`). O handle fica guardado no IndexedDB, e cada endereço salvo grava no mesmo arquivo.
- No Android, sem essa API: `navigator.share({files})`, ou download com o mesmo nome do arquivo.
- Ao importar uma planilha que já tem a coluna "Endereço", os endereços entram no app quando ele ainda não conhece o contrato.

## Ideias
- Exportar e importar backup das anotações.
- Rota do dia por bairro, extraindo o bairro do endereço.
