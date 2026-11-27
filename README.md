# Contratos em atraso

App (PWA) para trabalhar a planilha **contratos-em-atraso** (colunas: Cliente, Telefone, Contrato, Vendedor, Dias em atraso, Valor) e completar o **endereço** de cada cliente.

## Como funciona o endereço
- Cada ficha de cliente tem um campo **Endereço**.
- Quando você salva o primeiro endereço, o app cria a coluna **"Endereço"** na planilha e preenche a linha daquele contrato. Os próximos endereços vão para a mesma coluna.
- Ao abrir uma planilha que já tem a coluna "Endereço", o app lê os endereços. Por isso, quem recebe a planilha e abre no app já vê tudo preenchido.
- O app também lembra os endereços pelo número do contrato. Se chegar uma planilha nova sem endereço, ele preenche os que já conhece.

### No PC (Chrome ou Edge)
Clique em **Abrir planilha**, escolha o arquivo e permita a edição. A partir daí, **cada endereço salvo é gravado direto nesse mesmo arquivo**. Se a planilha estiver aberta no Excel, feche-a antes, porque o Windows bloqueia a gravação.

### No celular (Android)
O celular não permite que um app web altere um arquivo que já está nele. Depois de adicionar os endereços, toque em **Salvar / enviar planilha**. O app gera o mesmo arquivo, com o mesmo nome, já com a coluna "Endereço", e abre o menu de compartilhar, de onde você manda pelo WhatsApp ou e-mail ou salva por cima do arquivo.

## Privacidade
A planilha é lida e gravada dentro do navegador. Nenhum dado é enviado para servidor.

## Arquivos
- `index.html`: o app inteiro
- `sw.js`: funcionamento offline. **Aumente `CACHE` a cada mudança.**
- `manifest.webmanifest`, `icon-*.png`: instalação como app
- O SheetJS 0.18.5 (que lê e grava .xlsx) vem do cdnjs e fica guardado no aparelho.
