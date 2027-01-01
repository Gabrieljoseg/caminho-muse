# 02 — Concorrentes e benchmark

Checagem: 2026-12-31, sem hands-on em aparelho. Método da skill `app_competitor_benchmark`: mesma rubrica para todos, promessa da listagem separada de evidência de avaliações, storefront/língua separados quando possível, incerteza marcada. Notas completas em `../research/concorrentes.md`; matriz em `02-matriz-concorrentes.csv` (19 apps).

## Correção de premissa (o achado mais importante)

**Não há vazio em português, nem app único que cubra tudo — há as duas coisas ao mesmo tempo:**

1. **Português já existe nos líderes:** Buen Camino (9–10 idiomas incl. PT), Wise Pilgrim (9 incl. PT, listagem pt-BR), Camino Love, CaminoTool e todos os genéricos já falam português.
2. **Já existe concorrente brasileiro direto mirando 2027:** **Meu Caminho** — PWA fora das lojas, R$ 147 único via Hotmart/Pix, 10 caminhos, 1.504 hospedagens com tel/WhatsApp e data de consulta, preparação desde o Brasil (documentos/EES-ETIAS, credencial nas 7 associações BR, treino 60 dias, mochila, orçamento R$/€, comunidade, +7 guias PDF). Limites confessados: não reserva, sem vagas ao vivo, **não grava track GPS**, sem reviews de loja.
3. **Nenhum cobre tudo bem:** contagem de 136.366 comentários do r/CaminoDeSantiago (jan/2024–ago/2026) mostra uso em combinação — app offline (Ninja/Buen Camino/Wise) + Gronze web para cama/telefone + WhatsApp para reservar (2ª ferramenta mais citada). Gronze 1.164 menções, Ninja 560, Buen Camino 457, Wise Pilgrim 435; nenhum outro chega a 30.
4. **O mercado está enchendo para 2027:** PeregriNeo (pré-lançamento, PT, €6,99/Camino), Camino Mío, Caminos.pt (áudio PT), Bicigrino.app (bike pt-BR), Pilgram (comunidade). Velocidade e distribuição importam mais que lista de features.

## Rubrica única /50

Rotas 8 · Offline/GPS 8 · Albergues+contatos 8 · Idiomas/localização 7 · Preparação/integrações 5 · Preço/transparência 5 · Avaliações/temas 5 · Cadência de atualização 4. Scores comparáveis entre si; pré-lançamento pontuado sobre promessa; genéricos penalizados de propósito no job Camino.

## Ranking

| App | Score | Leitura |
|---|---:|---|
| Buen Camino | 42 | Guia mais completo: 45–51 rotas, 9–10 idiomas, offline, alertas; pay-what-you-want (~€9/ano sugerido) |
| Wise Pilgrim | 40 | Guia-livro sem etapas fixas, WhatsApp de reserva pronto no idioma local, privacidade exemplar ("Data Not Collected"); oferta All vs guias confusa |
| Camino Ninja | 38 | Simples, grátis, offline, anônimo, reserva interna; PT não verificado, pouco guia |
| **Meu Caminho (BR)** | 37 | Melhor preparação PT-BR/Brasil; sem GPS track/reserva/reviews, R$ 147 contra grátis |
| Gronze + Maps | 36 | Melhor base de albergues/telefones (fichas tocadas diariamente); **sem offline**, sem PT |
| Camino Love | 34 | PT, reserva, carimbos; offline/privacidade não verificados |
| PeregriNeo* | 33 | *Promessa pré-lançamento: plano+offline+família, PT, €6,99/Camino |
| Camino Mío | 32 | Plan+walk+lembretes; sem PT |
| CaminoTool / Mapy | 30 | 27 rotas PT offline mas parado desde mai/2025 / melhor mapa genérico, sem albergues |
| Komoot / Wikiloc / CNIG / Bicigrino | 28 | Fortes num nicho, fracos no job completo |
| AllTrails / Caminos.pt | 27 | Tracking/comunidade ou áudio PT; não resolvem cama/etapa |
| Forwalk | 26 | Planejador web + GPX/PDF; não é guia offline |
| Xunta Camino Santiago | 25 | Oficial só Galiza, 2,8★ ES, quase ninguém usa |
| Pilgrim.es | 18 | Agência/serviços; app histórico não localizado nas lojas |

Detalhe por app (promessa vs evidência, preços por storefront, privacidade) em `../research/concorrentes.md`.

## Preço — onde está a âncora

O job Camino é **grátis** na cabeça do peregrino: Ninja/Gronze/CaminoTool/CNIG/Xunta grátis; Buen Camino pay-what-you-want; Wise Pilgrim €0,99/rota ou ~€5–8 bundle; PeregriNeo €6,99/Camino único. Genéricos cobram assinatura porque servem o ano todo. Os R$ 147 do Meu Caminho só se sustentam como pacote preparação+guias+comunidade em PT-BR, não pelo mapa. **Assinatura mensal para 30 dias de Camino luta contra essa âncora.**

## Decisões

### Copiar
- Offline-first de verdade (baixar rota+albergues no wifi, funcionar em modo avião; testar em modo avião antes de declarar pronto).
- Cama é o job nº 1 em 2027: albergues por povoado incl. entre etapas, telefone/WhatsApp 1-toque, preço + data de verificação, plano B quando enche, mensagem de reserva pronta em ES/PT.
- Planner por ritmo/dias que recalcula datas e onde durmo cada noite.
- Preparação desde casa em PT-BR (Meu Caminho provou demanda): credencial no Brasil, EES/ETIAS, transporte até a partida, treino progressivo, mochila/peso, orçamento R$/€, frases em espanhol.
- Privacidade como feature: sem conta para o core, sem rastreamento, família opt-in, SOS 112 + coordenadas offline.
- Preço único transparente por Camino/temporada; core grátis.

### Evitar
- Assinatura-armadilha, paywall antes de mostrar valor, "grátis" com offline pago escondido.
- Depender de conexão para mapa/albergues (erro Gronze Maps); prometer navegação sem track GPS; dados sem data de verificação.
- 45 rotas rasas em vez de 4–6 rotas fundas.
- Prometer reserva/vagas ao vivo sem inventário real; substituir credencial/Compostela (papel continua exigido).
- Lançar sem PT-BR **e** PT-PT revistos por humanos e sem reviews nas lojas BR/PT.

### Onde está a abertura real

Não é "app em português" nem "mapa offline". É a **junção que ninguém entrega inteira para o peregrino brasileiro/português de primeira vez em 2027**: preparação PT-BR desde o Brasil + guia offline com GPS/track e albergues verificados com WhatsApp pronto + plano anti-lotação do Ano Santo (reservar cedo, etapas alternativas fora dos gargalos Sarria/Tui, plano B por noite) + preço único em R$ (Pix) sem assinatura, nas lojas com prova social. Meu Caminho tem a primeira metade e cobra R$ 147 sem GPS/reserva/reviews; Buen Camino/Wise têm a segunda sem preparação brasileira nem comunidade PT-BR. Secundário: PT-PT profundo (22,8 mil peregrinos/ano) — bike pt-BR já tem dono (Bicigrino).

## Incertezas / hands-on pendente

Avaliações/downloads BR/PT/ES de vários apps, offline real do Camino Love, PT da Xunta (fontes divergem), app Pilgrim não localizado, privacidade Buen Camino/Gronze não lida, lançamento PeregriNeo e qualidade dos dados do Meu Caminho — tudo marcado "não verificado" na matriz. Fechar com teste em aparelho: mesma tarefa em todos, modo avião, persona fictícia, sem compra/trial (roteiro curto; esforço do Gabriel só no que não dá para ver de fora).
