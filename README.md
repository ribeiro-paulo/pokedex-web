<h1 align="center">Pokédex Web</h1>

<p align="center">
  <strong>Encontre seus Pokémon favoritos.</strong><br>
  Pokédex web que lista espécies, busca por nome e mostra detalhes de cada Pokémon com evolução e movimentos.
</p>

<p align="center">
  <a href="https://pokedex-web-nu.vercel.app/"><img src="https://img.shields.io/badge/demo-online-42b883" alt="Demo online"></a>
  <img src="https://img.shields.io/badge/Vue.js-3-42b883?logo=vuedotjs&logoColor=white" alt="Vue.js 3">
  <img src="https://img.shields.io/badge/Vuetify-3-1867C0?logo=vuetify&logoColor=white" alt="Vuetify 3">
  <img src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" alt="Vite 5">
  <img src="https://img.shields.io/badge/dados-PokéAPI-EF5350" alt="PokéAPI">
</p>

<p align="center">
  <img src="docs/images/lista.webp" alt="Lista de Pokémon com busca" width="800">
</p>

## Sumário

- [Sobre](#sobre)
- [Telas](#telas)
- [Funcionalidades](#funcionalidades)
- [Como funciona](#como-funciona)
- [Tecnologias](#tecnologias)
- [Como executar](#como-executar)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Contribuindo](#contribuindo)

## Sobre

A **Pokédex Web** é uma aplicação de página única que reúne informações sobre as espécies Pokémon. Os dados vêm da [PokéAPI](https://pokeapi.co/), e a interface mostra cada espécie em um cartão com sprite, tipos e a cadeia de evolução.

## Telas

<table>
  <tr>
    <td align="center"><img src="docs/images/lista.webp" alt="Lista de Pokémon" width="420"><br><sub>Lista com cartões coloridos por tipo</sub></td>
    <td align="center"><img src="docs/images/detalhes.webp" alt="Detalhes de um Pokémon" width="420"><br><sub>Detalhes com evolução e movimentos</sub></td>
  </tr>
</table>

## Funcionalidades

| Recurso | Descrição |
|---|---|
| **Lista de Pokémon** | Cartões com número, nome, sprite e tipos, organizados em grade. |
| **Busca** | Filtra a lista pelo nome, sem diferenciar maiúsculas de minúsculas. |
| **Cores por tipo** | Cada cartão usa a cor do tipo principal do Pokémon (veneno, planta, inseto, terra e outros). |
| **Detalhes** | Ao abrir um Pokémon, a janela mostra o nome, os tipos e a imagem em destaque. |
| **Evolução** | Linha do tempo com a cadeia evolutiva da espécie. |
| **Movimentos** | Lista de golpes que o Pokémon pode aprender. |

## Como funciona

```mermaid
flowchart LR
    A[Usuário abre a Pokédex] --> B[Carrega a lista da PokéAPI]
    B --> C[Pesquisa pelo nome]
    C --> D[Escolhe um Pokémon]
    D --> E[Busca espécie e cadeia de evolução]
    E --> F[Exibe detalhes, evolução e movimentos]
```

1. Ao abrir, o app consulta a PokéAPI e monta os cartões da lista.
2. O campo de busca filtra os cartões enquanto o usuário digita.
3. Ao clicar em um Pokémon, o app busca a espécie e a cadeia de evolução e abre a janela de detalhes.

## Tecnologias

- **Vue.js 3**
- **Vuetify 3** para os componentes de interface
- **Vite** como ferramenta de build e servidor de desenvolvimento
- **Sass** para os estilos
- **Axios** para as requisições à PokéAPI

## Como executar

Pré-requisito: Node.js instalado.

```bash
git clone https://github.com/ribeiro-paulo/pokedex-web.git
cd pokedex-web
npm install
npm run dev
```

Abra o endereço mostrado pelo Vite no terminal (geralmente `http://localhost:5173`).

## Estrutura do projeto

```
src/
├── App.vue               # Componente raiz
├── main.js               # Inicialização do Vue e dos plugins
├── components/           # Header, List, Card, PokemonInfo e Sprites
├── service/              # Chamadas à PokéAPI (pokemonService.js)
├── utils/                # Funções auxiliares (pokemon.js)
├── plugins/              # Configuração do Vuetify
└── styles/               # Estilos globais (SCSS)
```

## Contribuindo

Contribuições são bem-vindas! Faça um fork do repositório e envie um pull request com suas mudanças.
