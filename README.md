# Busca de filmes e elenco · Ruby on Rails

API de estudo que recebe um título, consulta o catálogo do TMDB e devolve informações do elenco em JSON.

## Fluxo da requisição

`GET /search/:movie` → [ApplicationController](./app/controllers/application_controller.rb) → [ApplicationHelper](./app/helpers/application_helper.rb) → TMDB

O controlador utiliza o idioma português do Brasil. A consulta depende de acesso externo e de uma chave própria do TMDB.

## Desenvolvimento

Use uma versão de Ruby compatível com o [Gemfile](./Gemfile) e Rails 5.2. Configure a variável de ambiente `TMDB_API_KEY` no processo do servidor. O controlador exige essa variável e não carrega arquivos de configuração por conta própria.

```sh
bundle install
bundle exec rails server
```

Com o servidor local em execução e uma chave válida, uma consulta de exemplo é `GET /search/Matrix`. Essa consulta acessa o serviço externo.

## Limitações

A resposta de erro atual agrupa falhas diferentes em uma mensagem de filme não encontrado. Para testar sem chamadas externas, simule o cliente TMDB com três cenários distintos — filme com elenco, busca vazia e falha de conexão.
