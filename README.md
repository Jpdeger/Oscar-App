# Oscar App — DS151

Projeto com duas partes:

- `servidor/` — **Sistema Central**: API REST/JSON em Node.js com banco SQLite (sem dependências externas).
- `app/` — **Oscar App**: aplicativo Android nativo em Java (minSdk/targetSdk 29).

## 1. Rodar o Sistema Central

Precisa do Node.js 22.13 ou mais novo.

```bash
cd servidor
node server.js        # escuta em http://localhost:3000
```

Na primeira execução, o servidor cria o banco `oscar.db`, carrega os filmes e diretores de `http://200.236.3.97` (ou da cópia em `servidor/data/` se a Academia estiver fora do ar) e cadastra os usuários de teste.
Para recriar o banco do zero, apague `oscar.db` e rode de novo.

### Usuários de teste

| Login | Senha | Situação |
|---|---|---|
| ana | ana123 | sem voto |
| bruno | bruno123 | sem voto |
| carla | carla123 | **já votou** (votos bloqueados) |
| diego | diego123 | nunca usado |
| elisa | elisa123 | nunca usado |

### Endpoints

| Método | Rota | Corpo | Respostas |
|---|---|---|---|
| POST | `/api/login` | `{"login","senha"}` | 200 `{usuario, token, voto}` · 400 campos vazios · 401 login/senha incorretos |
| POST | `/api/votos` | `{"login","token","filmeId","diretorId"}` | 201 voto registrado · 400 dados inválidos · 401 token inválido · 409 usuário já votou |
| POST | `/api/token` | `{"login","senha"}` | 200 `{token}` (gera novo token) · 400 · 401 |
| GET | `/filme.json`, `/diretor.json` | — | cópias locais das listas |

O login gera o token internamente: um inteiro aleatório de 0 a 100, único entre as sessões ativas, salvo na tabela `sessao` e ligado ao usuário. Um novo login troca o token.

### Banco de dados (SQLite)

- `usuario`: login `UNIQUE` com índice e senha guardada como hash scrypt com salt.
- `sessao`: `usuario_id UNIQUE` (FK) e `token UNIQUE CHECK 0..100`.
- `filme` e `diretor`: sincronizados a partir dos JSONs.
- `voto`: `usuario_id UNIQUE` (1 voto por usuário) e FKs para usuário, filme e diretor.
- Todos os campos obrigatórios são `NOT NULL`.

## 2. Rodar o app

1. Abra a pasta raiz (`trabalho-2`) no **Android Studio** e aguarde o Gradle sincronizar.
2. Deixe o servidor rodando no PC.
3. No **emulador**, o app usa `http://10.0.2.2:3000`, que é o "localhost" do PC visto de dentro do emulador.
   Em **celular físico**, troque `API_BASE` em `app/build.gradle` pelo IP do PC (ex.: `http://192.168.0.10:3000`). O celular e o PC precisam estar na mesma rede.
4. As listas de filmes e diretores vêm de `http://200.236.3.97` (`CATALOGO_BASE` em `app/build.gradle`).

## Telas

| Tela | O que faz |
|---|---|
| Login | Valida os campos (bloqueia vazios), envia POST `/api/login` e mostra o erro vindo do servidor. |
| Boas-vindas | Troféu salvo no app (`res/drawable/trofeu.xml`), token exibido em campo de texto e botões Votar Filme, Votar Diretor, Confirmar Voto e Sair. |
| Votar Filme | ProgressBar durante o carregamento, lista (RecyclerView) com pôster carregado pelo Glide, nome e gênero. Toque abre os detalhes. |
| Detalhes | Pôster grande, nome, gênero e botão Votar. O voto fica salvo no app e pode ser trocado. |
| Votar Diretor | RadioGroup montado a partir do JSON, com seleção única e confirmação salva no app. |
| Confirmar Voto | Mostra os dois votos (com opção "Trocar"), campo de token validado, POST `/api/votos` e AlertDialog com o resultado. Depois do sucesso, tudo fica bloqueado. |

As listas se adaptam a qualquer quantidade de itens. Filme sem foto mostra um pôster padrão.
