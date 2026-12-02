# Unicopa

![React Native](https://img.shields.io/badge/React%20Native-0.81-20232A?logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-SDK%2054-000020?logo=expo&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%2B%20Postgres-3FCF8E?logo=supabase&logoColor=white)

App mobile para acompanhar a **Copa do Mundo FIFA 2026**: calendário com os 104 jogos no horário de Brasília, jogos favoritos e palpites de placar para cada partida.

Trabalho desenvolvido em aula no curso de Análise e Desenvolvimento de Sistemas (UNIPAR).

## Funcionalidades

- **Cadastro e login** com Supabase Auth; a sessão fica salva no aparelho.
- **Calendário** com todas as fases do torneio, de fase de grupos à final. Os jogos aparecem agrupados por dia, com bandeiras das seleções, estádio e filtro por grupo.
- **Importação da tabela de jogos** com um toque: o app envia ao banco os 104 jogos de um arquivo JSON que vem junto com ele.
- **Favoritos:** marque os jogos que você quer acompanhar.
- **Palpites de placar:** salve o palpite como pendente, confirme quando tiver certeza e filtre entre pendentes e confirmados. Depois que a partida começa, o palpite fica bloqueado.

## Tecnologias

- React Native 0.81 com Expo SDK 54
- React Navigation (abas e pilha de telas)
- Supabase: autenticação e banco PostgreSQL
- AsyncStorage para manter a sessão

## Como rodar

1. Instale as dependências:

   ```bash
   npm install
   ```

2. Crie um projeto no [Supabase](https://supabase.com) com as tabelas abaixo e ative o **Row Level Security** em todas elas.

   | Tabela | Colunas usadas pelo app |
   | --- | --- |
   | `jogos` | `id`, `fase`, `grupo`, `partida`, `confronto`, `data_brasilia`, `hora_brasilia`, `hora_et`, `time_casa`, `time_fora`, `sigla_casa`, `sigla_fora`, `estadio`, `cidade`, `pais` |
   | `favoritos` | `usuario_id`, `jogo_id` |
   | `palpites` | `id`, `id_usuario`, `id_jogo`, `placar_time_casa`, `placar_time_fora`, `situacao` (`pendente` ou `confirmado`) |

3. Copie o `.env.example` para `.env` e preencha com a URL e a chave *publishable* do seu projeto:

   ```bash
   EXPO_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
   EXPO_PUBLIC_SUPABASE_KEY=sua-chave-publishable
   ```

4. Inicie o app e abra no Expo Go, no emulador ou no navegador:

   ```bash
   npx expo start
   ```

5. Crie uma conta no app e toque em **Importar jogos** no calendário para carregar a tabela.

## Estrutura

```
├── App.js              navegação (login, cadastro e abas principais)
├── screens/            Login, Cadastro, Calendário e Palpites
├── components/         cards de jogo e de dia
├── utils/              cliente do Supabase, datas e bandeiras
└── assets/
    ├── dados.json      tabela dos 104 jogos da Copa 2026
    └── jogos/          bandeiras das seleções
```
