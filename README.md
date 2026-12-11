# StreamVerse API

O StreamVerse é uma API de catálogo de filmes e séries, com os episódios associados a cada conteúdo.

## Tecnologias

- Java 17
- Spring Boot 4.2.0
- Spring Data JPA
- PostgreSQL no Supabase

## Endpoints

| Método | Caminho | O que faz |
| --- | --- | --- |
| `GET` | `/conteudos` | Lista todos os conteúdos do catálogo. |
| `GET` | `/conteudos/{id}` | Busca um conteúdo pelo ID. |
| `POST` | `/conteudos` | Cadastra um conteúdo. |
| `PUT` | `/conteudos/{id}` | Atualiza um conteúdo pelo ID. |
| `DELETE` | `/conteudos/{id}` | Exclui um conteúdo pelo ID. |
| `GET` | `/conteudos/{id}/videos` | Lista os vídeos do conteúdo, ordenados por temporada e número. |
| `GET` | `/videos/{id}` | Busca um vídeo pelo ID. |
| `POST` | `/conteudos/{id}/videos` | Cadastra um vídeo associado ao conteúdo indicado na URL. |
| `PUT` | `/videos/{id}` | Atualiza título, temporada, número, URL do YouTube e fim da abertura de um vídeo. |
| `PUT` | `/videos/{id}/progresso` | Atualiza o campo `segundosAssistidos` do vídeo. |
| `DELETE` | `/videos/{id}` | Exclui um vídeo pelo ID. |

### Cadastrar um conteúdo

Envie o JSON abaixo em `POST /conteudos`. O campo `tipo` aceita `FILME`, `SERIE` e `ANIME`.

```json
{
  "titulo": "Horizonte Distante",
  "descricao": "Uma equipe explora planetas desconhecidos.",
  "tipo": "SERIE",
  "genero": "Ficção científica",
  "urlCapa": "https://example.com/capa.jpg",
  "urlBanner": "https://example.com/banner.jpg"
}
```

### Cadastrar um vídeo

Envie o JSON abaixo em `POST /conteudos/{id}/videos`, substituindo `{id}` pelo ID de um conteúdo já cadastrado.

```json
{
  "titulo": "Primeira missão",
  "temporada": 1,
  "numero": 1,
  "urlYoutube": "https://www.youtube.com/watch?v=ID_DO_VIDEO",
  "fimAberturaSegundos": 30,
  "segundosAssistidos": 0
}
```

## Como rodar

1. Clone o repositório e entre na pasta do projeto.

   ```sh
   git clone https://github.com/joaotaioba/stream-verse.git
   cd stream-verse
   ```

2. Crie um arquivo `.env` na raiz, ao lado do `pom.xml`, e substitua os valores de exemplo pelos dados da sua conexão PostgreSQL.

   ```dotenv
   DB_URL=jdbc:postgresql://host.exemplo:5432/seu_banco
   DB_USER=seu_usuario_aqui
   DB_PASSWORD=sua_senha_aqui
   ```

3. Na IDE, execute o método `main` da classe `br.com.academiadosdevs.streamverse.StreamverseApplication` com a raiz do projeto como diretório de trabalho.
4. Acesse [http://localhost:8080/conteudos](http://localhost:8080/conteudos) para listar os conteúdos.

## Estrutura de pastas

Os pacotes ficam em `src/main/java/br/com/academiadosdevs/streamverse/`.

- `controller` recebe as requisições HTTP e define as respostas da API.
- `service` implementa as operações do catálogo e dos vídeos.
- `repository` acessa o banco de dados com o Spring Data JPA.
- `model` define as entidades `Conteudo` e `Video` e o enum `TipoConteudo`.

## Autor

Lucas Moura

Projeto feito no evento Primeira API com Spring, da Academia dos Devs.
