# Controle de Equipamentos - Claro

App em HTML para o controle diario de equipamentos do tecnico de telecom.

**Versão 1.6 - 06/12/2026 22:58**
Criado por: Fernando Sato

## Como usar

1. Extraia todos os arquivos deste ZIP para a mesma pasta.
2. Abra o arquivo `index.html` no navegador do celular ou do computador (recomendado: Chrome).
3. Nao separe o `index.html` do `logo.png` - a logo ao lado do titulo e carregada desse arquivo.

Nao precisa instalar nada nem ter servidor. Os registros ficam salvos no proprio navegador (localStorage), neste aparelho.

## Os 4 campos

1. **Numero do contrato** - clique no campo para colar automaticamente o numero que estiver na area de transferencia.
2. **Movimentacao** - toque em um dos dois botoes **Cliente** ou **Reversa** (nao e mais lista suspensa/dropdown). O botao escolhido fica destacado: verde para Cliente e vermelho para Reversa.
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
- **Salvar registro** - grava contrato, movimentacao, tipo, codigo, dia e hora do registro. Nao pede confirmacao: clicou, salvou.
- **Contadores na secao Registros** - no topo da secao aparecem **Total de equipamentos**, **Instalados** (registros de Cliente) e **Reversas** (registros de Reversa), atualizados automaticamente a cada salvar, duplicar, excluir ou importar. Cada contador tem uma cor diferente: **Total de equipamentos em azul**, **Instalados em verde** e **Reversas em vermelho** (fundo, borda e numero coloridos).
- **Sem rotulo Movimentacao nos registros** - nos registros salvos nao aparece mais o rotulo "Movimentacao" nem a palavra "Instalado". So aparece a etiqueta **Reversa**, e somente nos registros de Reversa. Registros de Cliente nao mostram etiqueta de movimentacao.
- **Registros salvos** - aparecem em lista, um por um, com cada informacao em sua propria linha (contrato, equipamento, codigo de barras, dia/hora do registro e, na Reversa, a etiqueta Reversa e a entrega).
- **Carregar registro** - basta **clicar no registro** na lista para trazer os dados de volta aos 4 campos. Nao tem mais bolinha (radio) para selecionar.
- **Duplicar** - botao "Duplicar" dentro de cada registro: cria uma copia com dia e hora novos (e sem entrega registrada).
- **Excluir** - botao "Excluir" dentro de cada registro.
- **Entrega (Reversa)** - registros de **Reversa** tem o botao **"Entrega"** dentro do proprio registro: ao clicar, o app registra o dia e a hora da entrega naquele registro. Registros de Cliente nao mostram esse botao.
- **Buscar** - filtre a lista por contrato, codigo ou tipo.
- O botao **"Ler codigo"** fica logo **abaixo do campo 4** (codigo de barras), em largura cheia. Os botoes "Carregar registro" e "Excluir selecionado" e o texto de ajuda abaixo do "Ler codigo" foram removidos - na area do formulario ficou somente o **"Salvar registro"**.

## Importar e exportar

- **Exportar JSON** - baixa `equipamentos.json` com todos os registros.
- **Exportar CSV** - baixa `equipamentos.csv` (separador `;`, abre no Excel).
- **Exportar PDF** - abre a impressao do navegador; escolha **"Salvar como PDF"**.
- **Importar JSON/CSV** - botao "Importar JSON/CSV": selecione um arquivo exportado anteriormente. Atencao: a importacao substitui a lista atual de registros.

## Tema

Tema escuro com vermelho Claro, logo ao lado do titulo "Controle de Equipamentos" e botoes coloridos por funcao (verde salvar, vermelho ler codigo/excluir, roxo entrega, azul-petroleo duplicar/importar, laranja exportar).

## Rodape e versoes

Rodape fixo do app: "Criado por: Fernando Sato - Versão 1.6 - 06/12/2026 22:58"

A cada atualizacao, a versao sobe +0.1 e a data/hora do rodape e atualizada.

- Versão 1.0 - 28/11/2026 20:37
- Versão 1.1 - 06/12/2026 21:11
- Versão 1.2 - 06/12/2026 21:25 - versao HTML avulsa (arquivo unico para navegador) com README, distribuida em ZIP.
- Versão 1.3 - 06/12/2026 22:00 - mira em + na leitura pela camera: so le o codigo que estiver na mira. Nenhum campo foi alterado nesta versao.
- Versão 1.4 - 06/12/2026 22:17 - salvar sem confirmacao; registros em lista com quebra de linha, carregados so com um clique (sem bolinha/radio); botao Entrega dentro de cada registro de Reversa e novo botao Duplicar; texto abaixo do "Ler codigo" removido; botoes "Carregar registro" e "Excluir selecionado" removidos (no formulario ficou so o "Salvar registro"); botao "Ler codigo" movido para logo abaixo do campo 4. Nenhum campo foi alterado nesta versao.

## Arquivos deste ZIP

- `index.html` - o app completo
- `logo.png` - logo da Claro exibida no cabecalho
- `README.md` - este arquivo
- Versão 1.5 - 06/12/2026 22:49 - contadores Total de equipamentos / Instalados / Reversas no topo da secao Registros; rotulo "Movimentacao" removido dos registros salvos (so aparece a etiqueta Reversa, e so na Reversa; nada de "Instalado" nos registros de Cliente); campo 2 virou dois botoes Cliente / Reversa no lugar do dropdown. Nenhum outro campo foi alterado nesta versao.
- Versão 1.6 - 06/12/2026 22:58 - cores diferentes nos 3 contadores da secao Registros: Total de equipamentos em azul, Instalados em verde e Reversas em vermelho. Nenhum outro campo foi alterado nesta versao.
