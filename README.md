# Valdora

Dois jogos mobile de temática medieval que rodam direto no navegador, feitos em HTML, CSS e JavaScript puro, sem framework e sem servidor.

**Jogue agora:** `https://GusBor.github.io/valdora/`

| Crown & Harvest | Merge Kingdom |
|---|---|
| ![Tela inicial do Crown & Harvest](docs/screenshots/crown-and-harvest-titulo.jpg) | ![Tela inicial do Merge Kingdom](docs/screenshots/merge-kingdom-titulo.jpg) |
| ![Fazenda no Crown & Harvest](docs/screenshots/crown-and-harvest-jogo.jpg) | ![Tabuleiro do Merge Kingdom](docs/screenshots/merge-kingdom-jogo.jpg) |

## Os jogos

### Valdora: Crown & Harvest
Simulador de fazenda e progressão. O jogador ara a terra com o dedo, planta, colhe e vende, e sobe de camponês a rei.

- 8 títulos de nobreza, cada um com sua morada
- Mais de 100 missões divididas em capítulos
- Estações, chuva e seca que mudam o valor de cada cultura (trigo, cevada, linho e uva)
- Eventos com escolhas: mercadores, coletores de impostos, torneios e pragas
- Porto para comerciar com três reinos, pesquisa, decoração e sistema de dinastia

### Valdora: Merge Kingdom
Jogo de fusão (merge). Geradores criam peças, duas peças iguais viram uma maior, e os pedidos dos moradores reconstroem o reino.

- 4 cadeias de fusão: lavoura, obras, moradas e tesouros
- Fusão em cadeia (3 ou mais peças encostadas dão peças extras) e fusão de sorte
- 8 estágios do reino, áreas bloqueadas por névoa e pedidos reais com prazo
- Missões diárias, presente de 7 dias, feira de fim de semana e álbum de coleção

### Nos dois
- Português, inglês e espanhol
- Modo daltônico e texto grande
- Progresso salvo automaticamente no navegador (`localStorage`)
- Interface pensada para toque, em tela de celular e tablet
- Sem anúncio forçado

## Tecnologias

| Parte | Como foi feito |
|---|---|
| Lógica e interface | JavaScript puro (sem framework) |
| Renderização | Canvas 2D com `requestAnimationFrame` |
| Som | Web Audio API |
| Salvamento | `localStorage` |
| Distribuição | Um único arquivo HTML por jogo, com fontes e imagens embutidas, então funciona offline |

## Como rodar

Não precisa instalar nada. Baixe o repositório e abra o `index.html` de cada jogo no navegador:

```
crown-and-harvest/index.html
merge-kingdom/index.html
```

### Publicar no GitHub Pages
1. Suba o repositório no GitHub.
2. Vá em **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
4. Em um ou dois minutos o link `https://GusBor.github.io/valdora/` fica no ar.

## Estrutura

```
valdora/
├── index.html                 # página inicial com os dois jogos
├── crown-and-harvest/
│   └── index.html             # jogo completo
├── merge-kingdom/
│   └── index.html             # jogo completo
└── docs/screenshots/          # imagens deste README
```

## Próximos passos
- Empacotar os dois jogos como app Android e publicar na Play Store
- Login com Google e salvamento na nuvem
- Troca de presentes entre os dois jogos

## Autor
Gustavo · [LinkedIn](https://www.linkedin.com/in/gustavo-antunes-borges-159977264)
