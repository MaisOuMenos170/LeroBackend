# LeroBackend

![Node.js](https://img.shields.io/badge/Node-22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![License](https://img.shields.io/badge/License-ISC-blue?style=for-the-badge)

**API REST do Lero, app iOS de guia de lugares de Curitiba, com check-in por geofence, selos, roteiros e fotos e sugestões de lugares moderadas automaticamente.**

O Zanzar leva o usuário a bares, cafés, museus e parques da cidade. Este repositório é o backend: autenticação, catálogo de lugares, check-ins, selos, roteiros e o conteúdo enviado por usuários. Fotos e sugestões de lugares passam por pipelines automáticos que aprovam, rejeitam ou encaminham o caso para um moderador, sem nunca aprovar com base em evidência incompleta.

## Sumário

- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Começando](#começando)
- [Configuração](#configuração)
- [Pipeline de processamento de fotos](#pipeline-de-processamento-de-fotos)
- [Pipeline de validação de sugestões de lugares](#pipeline-de-validação-de-sugestões-de-lugares)
- [Endpoints](#endpoints)
- [Arquitetura](#arquitetura)
- [Testes e CI](#testes-e-ci)
- [Deploy](#deploy)
- [Equipe](#equipe)
- [Licença](#licença)

## Funcionalidades

- **Autenticação:** cadastro, login por e-mail e senha, login com Apple, access token (1 h) e refresh token (7 d), logout que invalida todos os tokens, redefinição de senha por código enviado por e-mail.
- **Lugares:** listagem por proximidade, busca por nome, apelido ou endereço (sem acento, sem diferenciar caixa) e detalhe. Seed a partir de `data/lugares.json`.
- **Check-in síncrono:** valida a distância ao lugar (`CHECKIN_RADIUS_METERS`, padrão 150 m), concede o selo e atualiza o progresso do roteiro em uma única transação MongoDB. Idempotente por `clientMutationId`.
- **Selos e roteiros:** um selo por categoria, roteiros curados com progresso por lugar.
- **Avatar, lugares salvos e reações pós-visita.**
- **Fotos de usuário** com moderação em camadas. Ver [Pipeline de fotos](#pipeline-de-processamento-de-fotos).
- **Sugestões de lugares** validadas contra o OpenStreetMap. Ver [Pipeline de sugestões](#pipeline-de-validação-de-sugestões-de-lugares).
- **Push notifications (APNs)** de reengajamento: inatividade, roteiro inacabado.
- **Observabilidade:** logs estruturados com `pino`, `reqId` em toda linha de log do request, campos sensíveis mascarados.

## Tecnologias

[![Node.js](https://img.shields.io/badge/Node-22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![Mongoose](https://img.shields.io/badge/Mongoose-9-880000?style=for-the-badge&logo=mongoose&logoColor=white)](https://mongoosejs.com)
[![Zod](https://img.shields.io/badge/Zod-4-3E67B1?style=for-the-badge&logo=zod&logoColor=white)](https://zod.dev)
[![JWT](https://img.shields.io/badge/JWT-access%20%2B%20refresh-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io)
[![sharp](https://img.shields.io/badge/sharp-0.35-99CC00?style=for-the-badge&logo=sharp&logoColor=black)](https://sharp.pixelplumbing.com)
[![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-1.30-005CED?style=for-the-badge&logo=onnx&logoColor=white)](https://onnxruntime.ai)
[![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-Nominatim-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://nominatim.org)
[![Supabase](https://img.shields.io/badge/Supabase-Storage-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![Resend](https://img.shields.io/badge/Resend-e--mail-000000?style=for-the-badge&logo=resend&logoColor=white)](https://resend.com)
[![Apple](https://img.shields.io/badge/Apple-Sign%20In%20%2B%20APNs-000000?style=for-the-badge&logo=apple&logoColor=white)](https://developer.apple.com)
[![Pino](https://img.shields.io/badge/Pino-10-687634?style=for-the-badge&logo=pino&logoColor=white)](https://getpino.io)
[![Vitest](https://img.shields.io/badge/Vitest-5-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)](https://vitest.dev)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Railway](https://img.shields.io/badge/Railway-deploy-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)](https://railway.com)

## Começando

Pré-requisitos: Node.js 20 ou superior e um cluster MongoDB com replica set (o check-in usa transação; o Atlas atende).

```bash
npm ci
cp .env.example .env     # preencha MONGODB_URI, JWT_SECRET e JWT_REFRESH_SECRET
npm run db:init          # cria collections e índices e roda o seed
npm run dev              # tsx watch src/index.ts
curl http://127.0.0.1:3000/health
```

O código usa a porta `8000` quando `PORT` não está definida; o `.env.example` define `3000`.

## Configuração

Só os nomes das variáveis. Valores ficam no `.env` (ignorado pelo git) e nas variáveis de cada ambiente no Railway.

| Variável | Para quê |
|---|---|
| `MONGODB_URI` | Conexão com o MongoDB (database `Zanzardb`). Obrigatória |
| `JWT_SECRET`, `JWT_REFRESH_SECRET` | Assinatura dos tokens. Obrigatórias e diferentes entre si; em produção, mínimo de 32 caracteres cada |
| `CHECKIN_RADIUS_METERS` | Raio do geofence do check-in |
| `SIGNUP_ENABLED` | Libera ou bloqueia `POST /register` (bloqueado por padrão em `NODE_ENV=development`) |
| `APPLE_BUNDLE_ID` | Audiência aceita no login com Apple |
| `RESEND_API_KEY`, `EMAIL_FROM` | E-mail do código de redefinição de senha |
| `OSM_USER_AGENT`, `OSM_NOMINATIM_URL` | Cliente do Nominatim usado nas sugestões de lugares |
| `PHOTO_STORAGE`, `PHOTO_STORAGE_DIR`, `PHOTO_PUBLIC_BASE_URL` | Armazenamento de fotos: `disk` (desenvolvimento) ou `supabase` |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_PRIVATE_BUCKET`, `SUPABASE_PUBLIC_BUCKET` | Buckets de fotos privado e público |
| `VISION_API_URL`, `VISION_API_KEY`, `VISION_MODEL`, `VISION_TIMEOUT_MS` | Camada de visão da moderação de fotos (endpoint compatível com OpenAI) |
| `ADMIN_USER_IDS` | IDs das contas que podem moderar fotos e sugestões |
| `APNS_*`, `PUSH_INACTIVITY_*` | Push notifications |
| `LOG_LEVEL` | `debug`, `info`, `warn`, `error`, `fatal` ou `silent` |

## Pipeline de processamento de fotos

Toda foto enviada por um usuário para um lugar passa por sanitização, checagem de duplicidade e cinco camadas de moderação. **Nada é publicado direto do upload**: a foto entra como `pending` em um bucket privado e só um worker, ou um moderador, a promove.

```mermaid
flowchart TD
    A["POST /places/:placeId/photos<br/>bytes brutos, até 10 MB"] --> B{"Maior de idade e<br/>termos aceitos?"}
    B -- não --> X1["403"]
    B -- sim --> C["Sanitização (sharp)"]
    C --> D{"Duplicada?"}
    D -- "cópia exata ou quase" --> X2["409 duplicate_photo"]
    D -- "parecida" --> E["pending, marcada<br/>possible_duplicate"]
    D -- não --> E2["pending"]
    E --> F[("Bucket privado")]
    E2 --> F
    F --> G["Worker de moderação<br/>5 camadas em paralelo"]
    G --> H{"decide()"}
    H -- "todas passaram" --> I["approved: cópia vai<br/>para o bucket público"]
    H -- "falha grave" --> J["rejected"]
    H -- "dúvida, erro ou<br/>camada ausente" --> K["needs_review:<br/>fila do moderador"]
    K --> L["Moderador aprova,<br/>rejeita ou remove"]
```

### 1. Sanitização e métricas (`image-processing.ts`)

Executada de forma síncrona no upload, com [sharp](https://sharp.pixelplumbing.com).

- **Formato pelos bytes, não pelo cabeçalho.** Só JPEG e PNG, identificados pelos primeiros bytes. `Content-Type` e nome do arquivo são ignorados.
- **Proteção contra arquivos hostis.** Limite de 40 megapixels (bomba de descompressão), lado mínimo de 320 px, arquivos truncados ou corrompidos são recusados em vez de decodificados pela metade.
- **Remoção de metadados.** A imagem é girada pela orientação EXIF, reduzida para no máximo 2048 px e **recodificada em JPEG** (qualidade 82, mozjpeg). O resultado não carrega EXIF, GPS nem comentários ICC da foto original.
- **Miniatura de 1024 px**, enviada à camada de visão no lugar da foto inteira.
- **Impressões digitais:** `sha256` dos bytes enviados, hash perceptual de 64 bits (pHash por DCT) da foto e da versão espelhada, brilho médio e nitidez (variância do laplaciano).

### 2. Duplicidade no upload

A foto é comparada com as já guardadas pela distância de Hamming entre pHashes, considerando cópias espelhadas.

| Resultado | Ação |
|---|---|
| `sha256` igual, ou distância de até 10 | `409 duplicate_photo`; a foto não é guardada |
| Distância de 11 a 17 | Segue como `pending`, marcada para a camada `duplicate` |
| 18 ou mais | Foto distinta |

Fotos rejeitadas mantêm os hashes para que não possam ser reenviadas, mas os arquivos são apagados após 30 dias.

### 3. Moderação em camadas (`moderation/`)

Um `ModerationWorker` consulta a fila a cada 15 s e também é acordado logo após cada upload. Cada camada devolve `pass`, `fail`, `doubt` ou `error`. Uma camada que lança exceção vira `error`: **uma camada quebrada nunca aprova**.

| Camada | O que verifica | Resultado |
|---|---|---|
| `quality` | Nitidez abaixo de 40 ou brilho abaixo de 25 (limiares medidos em amostra real) | `fail` com `low_quality`: rejeição automática |
| `duplicate` | Foto parecida com outra já enviada | `doubt` com `possible_duplicate` |
| `faces` | Detecção de rostos com UltraFace RFB-320 (modelo ONNX de 1,2 MB, ~5 ms por foto, roda no próprio processo). Rosto cobrindo 1% ou mais da imagem, ou 5 rostos ou mais | `doubt` com `face_prominent` |
| `context` | Confiança no autor: conta com menos de 7 dias sem check-in verificado, 2 ou mais fotos já recusadas, ou alguma foto já removida | `doubt` com `low_trust` |
| `vision` | Modelo de visão configurável (`VISION_MODEL`, endpoint compatível com OpenAI; os limiares foram medidos com Mistral Small 3.1) recebe a miniatura e responde com sinalizadores: nudez, violência, menores visíveis, dados pessoais (placa, documento, telefone, tela de celular), texto ofensivo, marca d'água, rosto em destaque e se a foto realmente mostra o lugar | Qualquer sinalizador vira `doubt` com o motivo correspondente |

A decisão final (`decide()`) segue três regras:

1. **Rejeita** só quando uma camada devolve `fail` com motivo grave (`nudity`, `violence`, `low_quality`).
2. **Aprova** só quando todas as camadas obrigatórias rodaram e passaram. Se a camada de visão não está configurada, toda foto vai para revisão em vez de ser aprovada com evidência parcial.
3. **Em qualquer outro caso**, incluindo erro, timeout e camada ausente, a foto vai para `needs_review`. Se a própria execução falha (storage fora do ar, bug), a foto também vai para um humano, nunca é aprovada por uma falha.

O resultado de cada camada, com as pontuações, fica gravado na foto, e cada transição gera um evento de auditoria.

### O que a pipeline faz com rostos

A pipeline **detecta e sinaliza rostos; ela não borra nem altera pixels da imagem**. Uma foto com rosto em destaque ou com pessoas reconhecíveis vai para a fila do moderador com o motivo `face_prominent`. Se for aprovada, é publicada como foi enviada, já sem metadados. O código registra que o app iOS repete a checagem de rostos no aparelho. O que o servidor "censura" automaticamente é o que a sanitização remove (EXIF, GPS) e o que ele impede de ir ao ar sem revisão (rostos, nudez, dados pessoais).

### 4. Depois de publicada

- **Fila do moderador:** página em `/admin` e API `GET /admin/api/photos`, `POST /admin/api/photos/:photoId/decision` (`approve`, `reject` ou `remove`). A decisão exige `expectedStatus`; se outro moderador já mexeu na foto, a resposta é `409 stale_review`.
- **Denúncias:** denúncias de 3 pessoas diferentes tiram uma foto aprovada do ar e a devolvem para `needs_review`.
- **Autor e visualizadores:** o autor pode apagar a própria foto e qualquer usuário pode bloquear o autor de uma foto.
- **Reprocessar:** `npm run photos:remoderate` reenvia fotos pela moderação automática depois que um limiar ou uma camada muda (`--dry-run` só conta; decisões de moderadores nunca são refeitas).

Os limiares e prazos estão em [`src/constants/user-photos.ts`](src/constants/user-photos.ts), com a amostra que justificou cada valor.

## Pipeline de validação de sugestões de lugares

O usuário pode sugerir um lugar que ainda não está no catálogo. A sugestão é validada contra o OpenStreetMap, passa por quatro camadas e termina aprovada (o lugar já entra no catálogo), rejeitada ou na fila de um moderador.

```mermaid
flowchart TD
    A["POST /place-suggestions"] --> B{"Corpo"}
    B -- "osmType + osmId" --> C["Servidor consulta o OSM<br/>(lookup)"]
    B -- "name + coordenadas<br/>(Apple Maps)" --> D{"Dentro da<br/>área de serviço?"}
    B -- "só coordenadas + endereço" --> M["needs_review<br/>manual_entry"]
    D -- não --> R0["rejected<br/>outside_area"]
    D -- sim --> E["Busca no OSM num raio de 500 m<br/>e compara o nome"]
    E -- "sem correspondência" --> M2["needs_review<br/>not_confirmed"]
    E -- "OSM indisponível" --> M3["needs_review<br/>layer_unavailable"]
    E -- "confirmado" --> F
    C --> F["4 camadas em paralelo:<br/>area, type, duplicate, context"]
    F --> G{"decide()"}
    G -- "todas passaram" --> H["approved: cria o lugar<br/>osm:tipo/id"]
    G -- "falha grave" --> R["rejected"]
    G -- "dúvida ou erro" --> Q["needs_review"]
    Q --> P["Moderador decide;<br/>aprovar cria o lugar"]
```

### Três formas de sugerir

| Corpo | Origem | Tratamento |
|---|---|---|
| `{ osmType, osmId, note? }` | Usuário escolheu um resultado de `GET /place-suggestions/search` | O servidor consulta o OpenStreetMap de novo. Nome, endereço e coordenadas **nunca** vêm do cliente |
| `{ name, coordinates, address, note? }` | Usuário escolheu um resultado do Apple Maps | Serve só como dica: o lugar precisa ser confirmado no OpenStreetMap (objeto com nome parecido num raio de 500 m) e os dados guardados são os do OpenStreetMap. Sem confirmação, vai para um moderador |
| `{ coordinates, address, note? }` | Versões antigas do app e "não encontrei" | Texto livre, sem o que checar: sempre revisão humana |

### Camadas (`place-suggestions/moderation.ts`)

| Camada | Regra | Resultado |
|---|---|---|
| `area` | Ponto dentro da caixa de Curitiba e região metropolitana | Fora: `fail` com `outside_area`, rejeição automática |
| `type` | Tags do OSM mapeadas para uma categoria Zanzar (restaurante, bar, café, museu, parque, ponto turístico, histórico, curiosidade, balada). Qualquer `historic=*` é aceito. Pontos de ônibus, escritórios e comércio que não é alimentação não entram | Não aceito: `fail` com `type_not_accepted`, rejeição automática |
| `duplicate` | Ver abaixo | `fail` com `duplicate` ou `doubt` com `possible_duplicate` |
| `context` | Conta com menos de 7 dias, ou autor com 2 ou mais sugestões recusadas | `doubt` com `low_trust` |

Detalhes da camada `duplicate`:

- O `place_id` `osm:<tipo>/<id>` já existe no catálogo: duplicata.
- Já existe lugar com nome parecido a menos de 50 m (400 m para parques, históricos e pontos turísticos, que o OSM desenha como áreas): duplicata. Nomes são comparados sem acento e sem diferenciar caixa; valem nome igual, um contido no outro (4 caracteres ou mais) ou 60% de palavras em comum.
- Já existe outra sugestão aberta para o mesmo objeto do OSM: duplicata.
- Um moderador já recusou esse objeto antes, ou há qualquer lugar a menos de 50 m: dúvida, vai para revisão.

### Decisão e promoção

`decide()` usa a mesma regra da moderação de fotos: aprova só se tudo passou, rejeita só por violação clara (`outside_area`, `type_not_accepted`, `duplicate`) e manda o resto para um humano, incluindo camadas que falharam ou não rodaram.

- **Aprovada:** `promoteToPlace` cria o lugar em `places` com `place_id` `osm:<tipo>/<id>`, `source: "community"` (para o `sync:lugares` não apagá-lo) e o selo da categoria. A operação é idempotente: o mesmo objeto do OSM nunca gera dois lugares. Se a criação falha, a sugestão vai para revisão e não se perde.
- **Moderador:** `GET /admin/api/place-suggestions?status=` lista a fila e `POST /admin/api/place-suggestions/:id/decision` aprova ou rejeita. Ao aprovar, a categoria é derivada de novo das tags do OSM gravadas (`422 unsupported_type` se não for aceita), e `expectedStatus` protege contra decisões concorrentes (`409 stale_review`).
- **Autor:** `GET /place-suggestions` devolve as sugestões do usuário com `status`, `decisionReason` e `placeId`.
- **Limites:** busca de 10 por minuto e 5 sugestões por dia por usuário. O cliente do Nominatim segue a política de uso público: `User-Agent` identificado, 1 requisição por segundo, cache de 10 minutos e busca só em envio explícito.

## Endpoints

Resumo. O contrato completo de request e response está em [`src/schemas/`](src/schemas) (Zod) e o código de cada rota em `src/modules/*/`. Rotas protegidas usam `Authorization: Bearer <token>`.

| Grupo | Rotas principais |
|---|---|
| Saúde | `GET /health` |
| Autenticação | `POST /register`, `/login`, `/login/apple`, `/refresh`, `/logout`; fluxo de redefinição de senha |
| Lugares | `GET /places`, `/places/search`, `/places/:placeId` |
| Fotos | `POST /places/:placeId/photos`, `GET /places/:placeId/photos`, `GET /user/:id/photos`, `GET`/`POST /user/:id/photo-terms`, denúncia, bloqueio, `DELETE` da própria foto |
| Sugestões | `GET /place-suggestions/search`, `POST`/`GET /place-suggestions` |
| Moderação (admin) | `GET /admin/api/photos`, `POST /admin/api/photos/:id/decision`, `GET /admin/api/place-suggestions`, `POST /admin/api/place-suggestions/:id/decision` |
| Check-in e reações | `POST`/`GET /checkIn`, `POST`/`GET /rating` |
| Roteiros e selos | `GET /itineraries`, `POST /itineraries/:slug/activate`, `GET /stamps/:stampId` |
| Usuário | `GET`/`DELETE /user/:id`, `/user/:id/profile`, `/user/:id/saved-places`, `/user/:id/avatar` |

## Arquitetura

```text
src/
├── index.ts          entrada: env, rate limit global, rotas, worker de moderação, shutdown gracioso
├── config/           variáveis de ambiente e conexão com o MongoDB
├── modules/<x>/      routes → controller → service → repository
│                     auth, users, places, checkin, rating, stamps, itineraries,
│                     user-photos (+ moderation/), place-suggestions (+ osm/), place-links, sync
├── schemas/          contrato de request e response (Zod)
├── models/           schemas Mongoose
├── middlewares/      autenticação, validação, ownership, rate limit, logs
├── events/           regras de domínio reutilizadas pela API (check-in, progresso de roteiro)
└── constants/        categorias, limiares da moderação, regras de autenticação
models/ultraface/     modelo ONNX do detector de rostos
scripts/              setup, seed, migrações, validadores de $jsonSchema, dev
data/lugares.json     seed de lugares
admin/                página de moderação
```

Stack: Express 5, Mongoose 9, Zod 4, JWT (access e refresh), bcrypt, sharp, onnxruntime-node, helmet, express-rate-limit e pino. Banco: MongoDB Atlas. Fotos: Supabase Storage (produção) ou disco (desenvolvimento).

Mudou um schema usado pelo app? Atualize `scripts/contracts/swift-clients.json`; o workflow `schema-contract.yml` comenta no PR o que muda para o cliente Swift.

## Testes e CI

```bash
npm run typecheck
npm test            # vitest + testes legados rodados com tsx
```

- Testes novos vão em vitest (`*.vitest.ts`); o grupo legado (`*.test.ts`) não recebe testes novos.
- `.github/workflows/ci.yml` roda typecheck e testes em push e PR para `main` e `develop`.

## Deploy

Railway, com dois ambientes e um cluster Atlas para cada um.

| Ambiente | Branch | Cadastro (`/register`) |
|---|---|---|
| `development` | `develop` | Bloqueado (`403`) |
| `production` | `main` | Liberado |

O build roda `npm run build` e o start `npm start`, com healthcheck em `GET /health` (ver `railway.json`). Use `JWT_SECRET` e `JWT_REFRESH_SECRET` diferentes em cada ambiente.

## Equipe

<div align="center">

<table>
  <tr>
    <td align="center" width="200">
      <a href="https://github.com/bptiago">
        <img src="https://github.com/bptiago.png" width="90" alt="Tiago Prestes" /><br />
        <sub><b>Tiago Prestes</b></sub>
      </a><br />
      <sub>Programador</sub><br />
      <sub><a href="https://www.linkedin.com/in/bptiago/">LinkedIn</a></sub>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/DalPra0">
        <img src="https://github.com/DalPra0.png" width="90" alt="Lucas Dal Pra Brascher" /><br />
        <sub><b>Lucas Dal Pra Brascher</b></sub>
      </a><br />
      <sub>Programador</sub><br />
      <sub><a href="https://www.linkedin.com/in/lucas-dal-pra-2115692b6/">LinkedIn</a></sub>
    </td>
  </tr>
</table>

</div>

## Contribuindo

1. Abra um PR para `develop`; o `CODEOWNERS` pede review automático ao time.
2. Rota nova: schema Zod em `src/schemas`, módulo com routes, controller, service e repository, e `validateSchema` na rota.
3. Logue com `logger.child({ module, layer })` e campos estruturados. Nunca registre token, senha, corpo de request ou documento inteiro.
4. Segredos só no `.env`, nunca no repositório.

## Licença

ISC, conforme `package.json`.
