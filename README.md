<div align="center">

# PromoBot

**Monitoramento de promoções do Mercado Livre com legendas por IA e distribuição no Telegram**

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

![Status](https://img.shields.io/badge/status-encerrado-6B7280?style=flat-square)

</div>

<br>

<table align="center">
  <tr>
    <td align="center"><strong>2</strong><br><sub>projetos independentes</sub></td>
    <td align="center"><strong>Outbox</strong><br><sub>entrega sem duplicidade</sub></td>
    <td align="center"><strong>53</strong><br><sub>testes automatizados</sub></td>
    <td align="center"><strong>24/7</strong><br><sub>enquanto esteve no ar</sub></td>
  </tr>
</table>

## Sobre

Bot que monitorava promoções no Mercado Livre, enriquecia cada oferta com uma legenda gerada pelo Gemini e distribuía tudo automaticamente para um grupo do Telegram. O backend rodava 24/7 numa VPS própria, e o scraping rodava localmente para contornar o bloqueio de IP de datacenter.

O projeto foi encerrado e retirado da VPS em outubro de 2026. O código continua aqui como referência das decisões de arquitetura, detalhadas em [`docs/PROMOBOT_ARCHITECTURE.md`](docs/PROMOBOT_ARCHITECTURE.md).

## Como o projeto é dividido

O repositório tem dois projetos Java independentes, sem multi module Maven:

```
promo-bot-mercadolivre/
├── backend/         Spring Boot, rodava na VPS
└── scraper-local/   Java puro, sem Spring, roda na máquina do usuário
```

**Por que separar o scraper do backend?** O Mercado Livre responde `403 Forbidden` via CloudFront para requisições vindas de IPs de datacenter (confirmado em testes diretos na VPS). O scraping só funciona de IP residencial, então o scraper virou um processo separado, que roda no PC e envia as promoções para a VPS por HTTP autenticado. Postgres e RabbitMQ nunca ficavam expostos à internet.

## Pipeline

```mermaid
flowchart TD
    S[scraper-local<br>PC, 07h às 20h, a cada 30 min] -->|HTTPS + API key| I[POST /api/promocoes/ingestao]
    I -->|deduplicação por idExterno| Q[[RabbitMQ<br>fila.enriquecimento.promocao]]
    Q --> G[Gemini<br>legenda única, com fallback]
    G --> O[(Outbox<br>lease, backoff e limite de tentativas)]
    O --> T[Telegram Bot API]
    T --> GR[Grupo do Telegram]
```

Todo o fluxo roda por schedulers, sem intervenção manual, do scraping até a mensagem no grupo.

## Funcionalidades

| Área | O que faz |
|---|---|
| **Scraping** | Página de ofertas com paginação, filtro por desconto mínimo e deduplicação por `idExterno` |
| **Ingestão** | Autenticada por API key (`X-Ingestao-Api-Key`), comparada em tempo constante com `MessageDigest.isEqual` |
| **Enriquecimento** | Assíncrono via RabbitMQ e Gemini, com descrição genérica quando a IA falha ou expira |
| **Entrega** | Padrão Outbox com lease, timeout de 120 s, backoff exponencial e limite de tentativas |
| **Telegram** | Bot dedicado com webhook e deduplicação de updates já processados |
| **Agendamento** | Janela de horário configurável (07h às 20h, America/Sao_Paulo) e modo `--once` para teste |
| **Configuração** | Variável de ambiente, depois arquivo de properties, depois valor padrão, nos dois projetos |

O canal original era o WhatsApp Cloud API, que ficou como suporte legado depois da troca para o Telegram.

## Stack

| Projeto | Tecnologias |
|---|---|
| Backend | Java 17, Spring Boot 4.1 em arquitetura hexagonal, PostgreSQL 16, Flyway, RabbitMQ, Gemini (`gemini-3.5-flash-lite`), Telegram Bot API |
| Scraper local | Java 17 puro, Playwright 1.48, `HttpClient` e `ScheduledExecutorService` nativos, Maven Shade, `java.util.logging`, serializador JSON próprio para os 7 campos do contrato |
| Infra | Docker Compose com 3 serviços (db, rabbitmq, app), healthchecks e limites de memória, Nginx e Certbot |

<details>
<summary><strong>Estrutura do backend</strong></summary>

<br>

```
src/main/java/com/eduar/promobot
├── domain
│   ├── model          Promocao, DestinoDistribuicao, MensagemOutbox
│   ├── port/out       Portas de saída
│   └── exception
├── application        Casos de uso, como EnviarMensagensPendentesUseCase
├── config             RabbitMQ, Gemini, Telegram
└── adapter
    ├── in
    │   ├── web        IngestaoPromocaoController, ScrapingController
    │   ├── webhook    TelegramWebhookController, WhatsAppWebhookController
    │   ├── messaging  Consumers do RabbitMQ
    │   └── scheduler  Outbox e scraping
    └── out
        ├── ia            Gemini
        ├── mercadolivre  Scraper embutido, anterior ao scraper local
        ├── messaging     Publisher do RabbitMQ
        ├── persistence   Repositórios JPA
        └── telegram      Cliente da Telegram Bot API
```

</details>

<details>
<summary><strong>Estrutura do scraper local</strong></summary>

<br>

```
src/main/java/com/eduar/promobot/scraperlocal
├── config        ScraperConfig, com validação de todas as properties
├── model         PromocaoEncontrada, CriteriosBusca
├── scraping      MercadoLivreScraper, OfertaCard, OfertaExtractionScripts
├── ingestao      IngestaoClient, JsonSerializer, ResultadoIngestao
├── scheduling    ScrapingScheduler
├── application   ScrapingJob, que orquestra scraping e envio
└── Main          Composition root, com as dependências montadas à mão
```

</details>

## Como rodar

**Backend**

```bash
cd backend
docker compose up --build
```

Crie antes um `.env` com banco, RabbitMQ, Gemini, Telegram e a API key de ingestão (a lista completa está no `application.properties`). As migrations do Flyway rodam sozinhas.

**Scraper local** (Java 17)

```bash
cd scraper-local
cp config/scraper.properties.example config/scraper.properties
./mvnw package
java -jar target/scraper-local-0.0.1-SNAPSHOT.jar --once
java -jar target/scraper-local-0.0.1-SNAPSHOT.jar
```

A URL de ingestão vai no `scraper.properties`, e a `SCRAPER_INGESTAO_API_KEY` só como variável de ambiente, nunca em arquivo. O primeiro comando roda uma vez, para teste, e o segundo deixa o scheduler ligado. Com `scraping.headless=true` o Mercado Livre pode detectar o navegador automatizado, então vale validar localmente antes.

<details>
<summary><strong>Endpoints do backend</strong></summary>

<br>

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| POST | `/api/promocoes/ingestao` | Recebe as promoções do scraper local | API key |
| POST | `/admin/scraping/executar` | Dispara o scraper embutido | Admin |
| POST | `/webhook/telegram` | Updates do Telegram | Telegram |
| GET e POST | `/webhook/whatsapp` | Webhook legado do WhatsApp Cloud API | Meta |

</details>

## Testes

```bash
cd backend && ./mvnw test
cd scraper-local && ./mvnw test
```

| Projeto | Classes | O que cobre |
|---|---|---|
| Backend | `IngestaoPromocaoServiceTest`, `IngestaoPromocaoControllerTest` | Ingestão vinda do scraper local |
| Backend | `EnviarMensagensPendentesUseCaseRateLimitTest`, `...UrlInvalidaTest` | Rate limit e URL inválida no envio |
| Backend | `MensagemOutboxConcurrencyTest`, `MensagemOutboxRepositoryAdapterLeaseTest` | Concorrência e lease do Outbox |
| Backend | `TelegramBotAdapterTest`, `TelegramUpdateProcessorTest`, `TelegramWebhookControllerTest` | Integração e webhook do Telegram |
| Scraper | `ScrapingJobTest`, `ScrapingSchedulerTest` | Consolidação dos resultados, falha isolada e janela de horário |
| Scraper | `MercadoLivreScraperTest`, `OfertaExtractionScriptsTest`, `IngestaoClientTest` | Extração das ofertas e envio autenticado |

## O que ficou em aberto

* Preço De/Por na mensagem do Telegram, que hoje leva título, descrição e link
* Remover a menção residual ao WhatsApp no prompt da legenda
* Throttling por `chat_id` no scheduler do Outbox
* Rodar o scraper em `headless=true` sem disparar a detecção anti bot

<br>

<div align="center">

Feito por **Eduardo** · [LinkedIn](https://www.linkedin.com/in/eduardociudadf) · [GitHub](https://github.com/eduardo-Ciudad) · [Portfólio](https://eduardo.ciudadlab.com.br)

</div>
