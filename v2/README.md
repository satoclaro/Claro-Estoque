# Controle de Equipamentos - Claro

App em HTML para o controle diario de equipamentos do tecnico de telecom.

**Versão 1.3 - 06/12/2026 22:00**
Criado por: Fernando Sato

## Como usar

1. Extraia todos os arquivos deste ZIP para a mesma pasta.
2. Abra o arquivo `index.html` no navegador do celular ou do computador (recomendado: Chrome).
3. Nao separe o `index.html` do `logo.png` - a logo ao lado do titulo e carregada desse arquivo.

Nao precisa instalar nada nem ter servidor. Os registros ficam salvos no proprio navegador (localStorage), neste aparelho.

## Os 4 campos

1. **Numero do contrato** - clique no campo para colar automaticamente o numero que estiver na area de transferencia.
2. **Movimentacao** - escolha **Cliente** ou **Reversa**.
3. **Tipo de equipamento** - EMTA (HFC), ONT (GPON), Decoder, Smartcard, Chip ou Mesh Wi-Fi.
4. **Codigo de barras** - digite ou leia com a camera.

## Funcoes

- **Ler codigo de barras pela camera** - botao "Ler codigo". Usa o recurso nativo do navegador (BarcodeDetector, disponivel no Chrome para Android). Se o navegador nao tiver esse recurso, ou a camera nao for autorizada, digite o codigo manualmente no campo 4.
- **Mira em +** - ao abrir a camera, um sinal de **+ vermelho** aparece no centro da tela, sobre uma area destacada (60% da largura x 38% da altura, no centro). So e lido o codigo de barras cujo centro estiver dentro dessa mira. Se houver outro codigo ao lado fora da mira, ele e ignorado e o app mostra o aviso para centralizar o + sobre o codigo certo.
- **Reconhecimento automatico do tipo** - ao digitar ou ler o codigo, o app tenta identificar o equipamento e ja seleciona o tipo:
  - Comeca com `8955` ou tem 19-20 digitos (ICCID) -> **Chip**
  - Contem `MESH` -> **Mesh Wi-Fi**
  - Contem `GPON`/`ONT` ou comeca com ALCL, HWTC, ZTEG -> **ONT (GPON)**
  - Contem `EMTA`/`HFC`, ou codigo hexadecimal de 12 caracteres (MAC) -> **EMTA (HFC)**
  - Contem `CARD` ou comeca com `SC`, ou 11-12 digitos -> **Smartcard**
  - Contem `DEC`, ou 14-15 digitos -> **Decoder**
  - Se nao reconhecer, escolha o tipo manualmente no campo 3.
- **Salvar registro** - grava contrato, movimentacao, tipo, codigo, dia e hora do registro.
- **Carregar registro** - selecione um registro na lista e clique em "Carregar registro", ou use o botao "Carregar" da propria linha, para trazer os dados de volta aos campos.
- **Excluir** - botao "Excluir" na linha ou "Excluir selecionado".
- **Entrega (Reversa)** - com um registro de **Reversa** selecionado, clique em "Entrega (Reversa)": o app registra o dia e a hora da entrega naquele registro.
- **Buscar** - filtre a lista por contrato, codigo ou tipo.

## Importar e exportar

- **Exportar JSON** - baixa `equipamentos.json` com todos os registros.
- **Exportar CSV** - baixa `equipamentos.csv` (separador `;`, abre no Excel).
- **Exportar PDF** - abre a impressao do navegador; escolha **"Salvar como PDF"**.
- **Importar JSON/CSV** - botao "Importar JSON/CSV": selecione um arquivo exportado anteriormente. Atencao: a importacao substitui a lista atual de registros.

## Tema

Tema escuro com vermelho Claro, logo ao lado do titulo "Controle de Equipamentos" e botoes coloridos por funcao (verde salvar, azul carregar, vermelho excluir, roxo entrega, laranja exportar, azul-petroleo importar).

## Rodape e versoes

Rodape fixo do app: "Criado por: Fernando Sato - Versão 1.3 - 06/12/2026 22:00"

A cada atualizacao, a versao sobe +0.1 e a data/hora do rodape e atualizada.

- Versão 1.0 - 28/11/2026 20:37
- Versão 1.1 - 06/12/2026 21:11
- Versão 1.2 - 06/12/2026 21:25 - versao HTML avulsa (arquivo unico para navegador) com README, distribuida em ZIP.
- Versão 1.3 - 06/12/2026 22:00 - mira em + na leitura pela camera: so le o codigo que estiver na mira. Nenhum campo foi alterado nesta versao.

## Arquivos deste ZIP

- `index.html` - o app completo
- `logo.png` - logo da Claro exibida no cabecalho
- `README.md` - este arquivo
