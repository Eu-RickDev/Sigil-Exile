# Sigil Exile

App para Windows que ajuda a montar e evoluir builds no **Path of Exile 2**.

**[⬇ Baixar a última versão](https://github.com/Eu-RickDev/Sigil-Exile/releases/latest)**: na página da release, baixe o `SigilExile-Setup-<versão>.exe` e rode.

![Tela de equipamento e status, com o item aberto como no jogo](imagens/equipamento.webp)

## O que ele faz

- **Importa o personagem** pelo poe.ninja, pelo código do Path of Building 2 ou por um arquivo `.xml`.
- **Calcula com o motor do PoB2**: dano, defesas, resistências e o golpe por tipo de dano.
- **Compara com guias** do Mobalytics a cada nível: passivas, gemas e equipamento.
- **Simula itens e craft**: currencies, omens e essências com os pesos de cada mod, e um passo a passo com o custo em exalted.
- **Busca no trade** e mostra onde gastar o seu dinheiro.
- **Gera o filtro de loot**.
- **Assistente de IA** que entende a sua build, com conversa por voz opcional.

## Telas

As imagens usam o personagem e o guia de exemplo que vêm no app. Para abrir os mesmos dados, clique em **Abrir exemplo** na tela inicial.

### Guia

Mostra quanto falta para o seu personagem chegar ao guia e o que fazer primeiro.

![Comparação do personagem com o guia de exemplo](imagens/guia.webp)

### Árvore de passivas

![Árvore de passivas com os nós alocados](imagens/arvore.webp)

### Onde gastar

Diga quanto você tem, o que quer melhorar e em quais peças. O app procura no trade e mostra o que compensa comprar.

![Onde gastar, com o orçamento, o que melhorar e as peças do inventário](imagens/onde-gastar.webp)

### Simulador de craft

Use as currencies num item de teste e veja a chance de cada mod.

![Simulador de craft com um anel raro e as currencies](imagens/craft.webp)

Ou escolha os mods que você quer: o app monta o passo a passo, com quantas currencies você deve gastar em média e o custo.

![Passo a passo para fazer um anel com vida e resistência a fogo](imagens/craft-passo-a-passo.webp)

### Filtro de loot

![Prévia de como os itens aparecem no chão com o filtro](imagens/filtro.webp)

## Requisitos

- Windows 10 ou 11, 64 bits.
- Microsoft Edge WebView2 Runtime. Já vem no Windows 11; no 10, o instalador avisa se faltar.

## Atualizações

O app confere ao abrir se há uma versão nova nesta página. Se houver, ele mostra o que mudou e atualiza com um clique: baixa o instalador daqui, confere o SHA-256 publicado na release e reabre na versão nova. O histórico completo fica em [Releases](https://github.com/Eu-RickDev/Sigil-Exile/releases).

## Privacidade

- Chaves de API e logins ficam só no seu computador.
- O app não lê a memória do jogo. Do jogo, ele só lê o arquivo de log, para acompanhar o nível do personagem.

## Licença e créditos

O app usa:
- o [Path of Building 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) (MIT);
- o filtro do [NeverSink](https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2);
- os pesos de mods do [PoE2DB](https://poe2db.tw) (CC BY-NC-SA 3.0).

As licenças vão junto com o app, na pasta `Licencas`.

Sigil Exile é um projeto de fã, sem ligação com a Grinding Gear Games. Path of Exile é marca da Grinding Gear Games.
