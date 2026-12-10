# Propostas A+

Portal de projetos e propostas da **A+.com Engenharia e Tecnologia**. Um único
endereço reúne todas as propostas, o painel para preencher valores e os links
de acesso enviados aos clientes.

## O que tem

| Endereço | Para quem | O que faz |
| --- | --- | --- |
| `/` | equipe (senha) | Lista das propostas por cliente, com status, total e links ativos |
| `/#/<slug>` | equipe | Painel: dados, materiais, serviços, resumo e links de cliente |
| `/p/<slug>/` | equipe | A proposta como o cliente vê |
| `/s/<token>/` | cliente | Só aquela proposta, até o link ser excluído ou expirar; a senha é opcional |

Propostas cadastradas:

- **Binatural · Formosa, GO** e **Binatural · Bahia**: apresentação técnica e
  proposta comercial do cluster Proxmox VE, em um deck só. As duas usam o mesmo
  modelo (`propostas/binatural-cluster/proposta.html`) e mudam só os dados.
- **Binatural · Formosa, GO · Rede óptica GPON**: projeto técnico e proposta
  comercial da rede óptica (OLT, caixas XFTTA, backbone 12FO e uplinks de 10G),
  com a topologia e as tabelas de fibras por DIO
  (`propostas/binatural-gpon/proposta.html`).
- **Binatural · Formosa, GO · Rede óptica GPON · projeto executivo**: o documento
  do projeto em página corrida (base: `Projeto_GPON_Binatural_Formosa_GO.docx`), sem valores, com PDF em A4
  (`propostas/binatural-gpon/projeto.html`).
- **Binatural · CFTV · padrão técnico corporativo**: o padrão de CFTV válido para
  todas as unidades, em página corrida, sem quantitativos
  (base: `Padrao Tecnico Corporativo CFTV Binatural REVISADO.docx`,
  `propostas/binatural-cftv/padrao.html`).
- **Binatural · Formosa, GO · CFTV · projeto técnico**: a aplicação do padrão na
  unidade de Formosa, com quantitativos, gravadores e materiais
  (base: `Projeto Tecnico CFTV Formosa-GO - Aplicacao do Padrao.docx`,
  `propostas/binatural-cftv/projeto-formosa.html`). As duas páginas são geradas a
  partir dos .docx por `PROJETO BINATURAL /projeto-cftv/docx-para-portal.py`.
- **Alphaville Residencial 2 · Controle de acesso Condfy**: apresentação ao
  conselho técnico e administrativo sobre a troca do InControl Web pelo Condfy
  (`propostas/alphaville-condfy/proposta.html`). Só o responsável do último
  slide (nome, cargo, telefone e e-mail) é editável no painel, aba Dados; não
  tem materiais nem serviços. Gerada a partir do deck no formato Slides por
  `alphaville /portal/converter.py`, sem as notas do apresentador.
- **Alphaville Residencial 2 · Relatório técnico e levantamento**: apresentação
  ao Conselho Diretor com histórico, inventário dos equipamentos (comodato e
  patrimônio da Associação), pontos de atenção, recomendações técnicas e o
  Condfy (`propostas/alphaville-relatorio/proposta.html`). Gerada por
  `alphaville /portal/relatorio/build.py`; só o responsável do último slide é
  editável no painel, aba Dados.
- **UFV Samambaia · CFTV térmico de perímetro**: apresentação hospedada como
  está, sem campos editáveis.

## Painel de valores

As listas de **materiais** e **serviços** são editadas no próprio painel:
adicionar, remover, renomear, mudar descrição, grupo, referência interna e
ordem. A lista do cadastro (`lib/registro.js`) é só o ponto de partida; depois
do primeiro salvamento a lista da proposta passa a ser a do painel, e
“Restaurar itens do modelo” volta para a do cadastro. Itens de materiais com o
mesmo grupo aparecem juntos sob o mesmo título no deck, e tabelas longas
reduzem a fonte sozinhas para caber no slide (até cerca de 20 linhas).

Cada item tem **custo**, **margem** e **preço**. Custo
com margem (ou a margem padrão da aba Dados) gera o preço sugerido; digitar um
preço substitui o cálculo. Totais e valores por extenso são calculados sozinhos.

- Custo, margem e referência interna **nunca** saem para o cliente: `api/dados.js`
  entrega só o que aparece na proposta.
- O slide de **investimento** só aparece para o cliente quando todos os itens têm
  preço. Enquanto faltar algum, ele some do deck do cliente e a equipe vê a prévia
  parcial em amarelo. “Mostrar o slide de investimento ao cliente”, na aba Dados,
  esconde o slide mesmo com os valores fechados.
- “Mostrar o valor de cada item” liga as colunas de preço nas tabelas do deck.
- Salvou, a proposta já muda. Não precisa de novo deploy.

## PDF

O PDF é só da equipe (`/p/`). Cada proposta tem botão de PDF: nos controles do deck (ícone de download), na
barra do CFTV térmico, nos cartões do portal e no painel. O navegador abre a
janela de impressão já configurada; é só escolher **Salvar como PDF**. O deck
sai com um slide por página em 16:9 e texto selecionável. `?pdf=1` no endereço
abre a janela direto.

## Proteção no link de cliente

No link de cliente (`/s/`), toda proposta e projeto abre protegido
(`api/protecao.js`, incluído pelas páginas como `protecao.js`):

- sem botão de PDF, e imprimir ou “salvar como PDF” sai só com um aviso;
- atalhos de imprimir e salvar, menu de contexto, seleção e cópia desligados;
- uma cortina cobre o conteúdo quando a janela perde o foco ou quando os
  atalhos de captura do sistema são pressionados, e só sai com um clique.

Captura e gravação de tela não podem ser totalmente impedidas por uma página
web: câmera de celular, gravador já em execução e captura por botão em
celular passam. Toda proposta nova precisa de `<script src="protecao.js"></script>`
no `<head>`.

## Links de cliente

Na aba **Links de cliente** de cada proposta: informe para quem é o link e, se
quiser, em quantos dias expira. O link é copiado na hora. A lista mostra
acessos e último acesso, e **Excluir** corta o acesso imediatamente.

A **senha de acesso** é opcional. Preenchida ao gerar o link (ou depois, em
**Definir senha**), o cliente precisa informá-la antes de abrir a proposta. O
portal guarda só o hash, então a senha não aparece de novo: anote e envie ao
cliente por um canal diferente do link. Trocar a senha derruba quem já tinha
entrado; salvar em branco remove a proteção. Dez senhas erradas bloqueiam o
link por 15 minutos.

## Como funciona

- `middleware.js` roda antes de qualquer arquivo (Vercel Edge Middleware).
  Sem login, nada sai do servidor além de `/pub/` e dos links de cliente
  válidos. `/p/` e `/s/` são reescritos para a pasta da proposta.
- `lib/registro.js` cadastra as propostas e define os campos e itens editáveis.
- `lib/calc.js` calcula preços, totais e extenso, e gera a visão do cliente.
- `lib/store.js` guarda dados e links no Redis (Upstash) pela API REST.
- `api/admin.js` é a API do painel; `api/dados.js`, os dados de cada proposta.
- A página da proposta busca `dados.json` e preenche os elementos `data-f`,
  `data-lista`, `data-t` e `data-x`.

## Publicação na Vercel

1. Importar o repositório na Vercel com o preset **Other**, sem comando de build.
2. Em **Storage**, adicionar **Upstash for Redis** (Marketplace) e conectar ao
   projeto. Ele cria `KV_REST_API_URL` e `KV_REST_API_TOKEN`.
3. Em **Settings › Environment Variables**, nos três ambientes:

| Variável | Conteúdo |
| --- | --- |
| `SITE_PASSWORD` | senha da equipe |
| `AUTH_SECRET` | string aleatória longa, só para assinar o cookie |

4. Refazer o deploy depois de criar as variáveis.

Sem Redis, o portal funciona mas guarda tudo em memória e avisa no topo do painel.
Trocar `AUTH_SECRET` derruba todas as sessões da equipe (links de cliente continuam).

## Uso local

```bash
npm run dev                 # http://localhost:3000, pede a senha
DEV_LOGADO=1 npm run dev    # entra direto como equipe
```

Sem as variáveis do Redis, os dados ficam em memória enquanto o servidor roda.

## Nova proposta

1. Criar a pasta em `propostas/<pasta>/` com o HTML e as imagens (caminhos relativos),
   com `<script src="protecao.js"></script>` no `<head>`.
2. Cadastrar em `lib/registro.js` com `slug`, `cliente`, `titulo`, `pasta` e `pagina`.
3. Para ter valores editáveis, definir `modelo` (campos e listas iniciais, que podem
   ser vazias) e marcar o HTML
   com `data-f`, `data-lista`, `data-t` e `data-x`, como no modelo da Binatural.
