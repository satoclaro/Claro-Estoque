# Controle de Equipamentos - Claro

App em HTML para o controle diario de equipamentos do tecnico de telecom.

**Versão 1.8 - 07/12/2026 01:23**
Criado por: Fernando Sato

## Como usar

1. Extraia todos os arquivos deste ZIP para a mesma pasta.
2. Abra o arquivo `index.html` no navegador do celular ou do computador (recomendado: Chrome).
3. Nao separe o `index.html` do `logo.png` - a logo ao lado do titulo e carregada desse arquivo.

Nao precisa instalar nada nem ter servidor. Os registros ficam salvos no proprio navegador (localStorage), neste aparelho.

## Os 4 campos

1. **Numero do contrato** - toque no campo para colar automaticamente o numero que estiver na area de transferencia, ou digite o numero.
2. **Movimento** - toque em um dos dois botoes **Cliente** ou **Reversa**. O botao escolhido fica destacado: verde para Cliente e vermelho para Reversa.
3. **Tipo de equipamento** - toque em um dos botoes (chips) **EMTA (HFC)**, **ONT (GPON)**, **Decoder**, **Smartcard**, **Chip** ou **Mesh Wi-Fi**. Nao e mais lista suspensa/dropdown: os botoes deixam a escolha mais rapida. O tipo escolhido aparece na caixa acima dos botoes e o botao fica destacado em verde.
4. **Codigo de barras** - digite ou leia com a camera.

O formulario nao tem mais textos de instrucao abaixo dos campos, para nao poluir o visual.

## Topo do app

O cabecalho segue o visual das fotos de referencia: logo da Claro a esquerda, titulo "Controle de Equipamentos", subtitulo "Registro diário do técnico • Claro" e, **no canto superior direito, um numero grande em vermelho com a quantidade de equipamentos registrados hoje**, com a palavra "hoje" abaixo dele. O numero e atualizado automaticamente a cada salvar, duplicar, excluir ou importar.

## Funcoes

- **Ler codigo de barras pela camera** - botao "Ler código", em largura cheia, logo abaixo do campo 4. Usa o recurso nativo do navegador (BarcodeDetector, disponivel no Chrome para Android). Se o navegador nao tiver esse recurso, ou a camera nao for autorizada, digite o codigo manualmente no campo 4.
- **Mira em +** - ao abrir a camera, um sinal de **+ vermelho** aparece no centro da tela, sobre uma area destacada (60% da largura x 38% da altura, no centro). So e lido o codigo de barras cujo centro estiver dentro dessa mira. Se houver outro codigo ao lado fora da mira, ele e ignorado e o app mostra o aviso para centralizar o + sobre o codigo certo.
- **Reconhecimento automatico do tipo** - ao digitar ou ler o codigo, o app tenta identificar o equipamento e ja seleciona o botao do tipo:
  - Comeca com `8955` ou tem 19-20 digitos (ICCID) -> **Chip**
  - Contem `MESH` -> **Mesh Wi-Fi**
  - Contem `GPON`/`ONT` ou comeca com ALCL, HWTC, ZTEG -> **ONT (GPON)**
  - Contem `EMTA`/`HFC`, ou codigo hexadecimal de 12 caracteres (MAC) -> **EMTA (HFC)**
  - Contem `CARD` ou comeca com `SC`, ou 11-12 digitos -> **Smartcard**
  - Contem `DEC`, ou 14-15 digitos -> **Decoder**
  - Se nao reconhecer, toque no botao do tipo no campo 3.
- **Salvar registro** - grava contrato, movimento, tipo, codigo, dia e hora do registro. Nao pede confirmacao: clicou, salvou. No formulario ficou somente o botao **"Salvar registro"**.

## Registros

- **Contadores que sao botoes de filtro** - na secao Registros, os antigos contadores viraram **5 botoes de filtro** clicaveis, cada um com sua cor no fundo, na borda e no numero, atualizados automaticamente. Toque em um deles para filtrar a lista; o botao ativo fica destacado com contorno branco:
  - **Total de equipamentos** (azul) - mostra todos os registros;
  - **Instalados** (verde) - somente registros de Cliente;
  - **Reversas** (vermelho) - somente registros de Reversa;
  - **Pendentes** (laranja) - somente reversas ainda sem entrega;
  - **Entregues** (roxo) - somente reversas ja entregues (com dia e hora de entrega).
- **Busca** - campo "Buscar contrato, código de barras ou tipo..." para filtrar a lista. Os antigos botoes de filtro duplicados abaixo da busca (Todos / Cliente / Reversa / Entregas pendentes) foram removidos: agora so os 5 botoes acima filtram.
- **Cartoes de registro** - cada registro aparece em um cartao no visual das fotos de referencia:
  - selos no topo do cartao: o **tipo de equipamento** (azul), **Cliente** (azul) ou **Reversa** (laranja) e, na reversa, **Entrega pendente** ou **Entregue**;
  - titulo grande **"Contrato"** seguido do numero;
  - codigo de barras em sua propria linha;
  - linha "Registrado em" com dia e hora do registro e, na Reversa, a linha da entrega (pendente ou com dia e hora).
- **Carregar registro** - basta **clicar no cartao** do registro para trazer os dados de volta aos 4 campos (sem bolinha/radio). O cartao tambem tem o botao **"Carregar"**.
- **Entrega (Reversa)** - registros de **Reversa** sem entrega tem o botao verde **"Entrega"** dentro do proprio cartao: ao clicar, o app registra o dia e a hora da entrega naquele registro. Registros de Cliente nao mostram esse botao.
- **Duplicar** - botao "Duplicar" dentro de cada registro: cria uma copia com dia e hora novos (e sem entrega registrada).
- **Excluir** - botao "Excluir" dentro de cada registro.

## Importar e exportar

Secao "Importar e exportar" com 4 botoes coloridos em grade, no visual das fotos de referencia:

- **Importar** (laranja) - selecione um arquivo JSON ou CSV exportado anteriormente. Atencao: a importacao substitui a lista atual de registros.
- **JSON** (roxo) - baixa `equipamentos.json` com todos os registros.
- **CSV** (verde) - baixa `equipamentos.csv` (separador `;`, abre no Excel).
- **PDF** (vermelho) - abre a impressao do navegador; escolha **"Salvar como PDF"**.

## Tema

Tema escuro com vermelho Claro, logo ao lado do titulo "Controle de Equipamentos" e botoes coloridos por funcao.

## Rodape e versoes

Rodape fixo do app: "Criado por: Fernando Sato - Versão 1.8 - 07/12/2026 01:23"

A cada atualizacao, a versao sobe +0.1 e a data/hora do rodape e atualizada.

- Versão 1.0 - 28/11/2026 20:37
- Versão 1.1 - 06/12/2026 21:11
- Versão 1.2 - 06/12/2026 21:25 - versao HTML avulsa com README, distribuida em ZIP.
- Versão 1.3 - 06/12/2026 22:00 - mira em + na leitura pela camera: so le o codigo que estiver na mira. Nenhum campo foi alterado nesta versao.
- Versão 1.4 - 06/12/2026 22:17 - salvar sem confirmacao; registros em lista com quebra de linha, carregados so com um clique (sem bolinha/radio); botao Entrega dentro de cada registro de Reversa e botao Duplicar; botoes "Carregar registro" e "Excluir selecionado" removidos (no formulario ficou so o "Salvar registro"); botao "Ler codigo" movido para logo abaixo do campo 4.
- Versão 1.5 - 06/12/2026 22:49 - contadores Total de equipamentos / Instalados / Reversas no topo da secao Registros; campo 2 virou dois botoes Cliente / Reversa no lugar do dropdown.
- Versão 1.6 - 06/12/2026 22:58 - cores diferentes nos 3 contadores da secao Registros: Total de equipamentos em azul, Instalados em verde e Reversas em vermelho.
- Versão 1.7 - 07/12/2026 00:34 - novo visual copiado das fotos de referencia: topo com a quantidade de equipamentos de hoje no canto superior direito; formulario sem textos abaixo dos campos; tipo de equipamento por botoes (chips) no lugar do dropdown; secao Importar e exportar com 4 botoes coloridos; registros em cartoes com selos, busca e filtros Todos / Cliente / Reversa / Entregas pendentes e botoes Carregar / Entrega / Duplicar / Excluir. Mantidos os 3 contadores Total / Instalados / Reversas e todas as regras anteriores. Nenhum campo foi alterado nesta versao.
- Versão 1.8 - 07/12/2026 01:23 - os 3 contadores da secao Registros (Total, Instalados e Reversas) viraram botoes de filtro; acrescentados o 4o botao de filtro Pendentes (laranja, reversas sem entrega) e o 5o botao Entregues (roxo, reversas ja entregues); removidos os botoes de filtro duplicados abaixo do campo de busca. Nenhum campo foi alterado nesta versao.

## Arquivos deste ZIP

- `index.html` - o app completo
- `logo.png` - logo da Claro exibida no cabecalho
- `README.md` - este arquivo
