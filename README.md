# App do Caminho de Santiago — pacote de planejamento

**Data:** 31 de dezembro de 2026 · **Papel:** Product Owner · **Estado:** planejamento, nenhum código iniciado, nada publicado, nenhum domínio comprado.
**Pesquisa de base:** `research/` (concorrentes, mercado/Xacobeo, rotas/dados/serviços, integrações/nomes) — checagem em 2026-12-31, fontes citadas em cada doc.

## A ideia, em uma frase

App para iPhone + site, multilíngue, pensado na experiência do peregrino do Caminho de Santiago no Ano Jacobeo de 2027: rotas oficiais, albergues com contato verificado, menu de serviços (Correos/transporte de mochila, compras, credencial, Compostela/encerramento), preparação física com Apple Health e ajuda para escolher o caminho conforme perfil, tempo e condicionamento.

## O que a pesquisa mudou no plano (ler antes de tudo)

1. **O Ano Santo já começou.** A Porta Santa abriu hoje, 31/12/2026. "Lançar antes de 2027" não existe mais: o alvo realista é estar nas lojas no **1º trimestre de 2027**, antes da Semana Santa e da vaga de planejamento da primavera, usando a PEJ27 (15–18/07) e o 25 de julho como pico de aquisição, não como data de lançamento.
2. **Já existe app pronto — vários, e bons.** Buen Camino (42/50 na nossa rubrica), Wise Pilgrim (40), Camino Ninja (38) e Gronze (36) cobrem guia offline + albergues, grátis ou ~€5. **Português não é vazio:** os líderes já têm PT. E já há concorrente brasileiro direto mirando 2027: **Meu Caminho** (PWA fora das lojas, R$ 147 único, preparação desde o Brasil, sem track GPS nem reserva). Vender "primeiro app em português" seria falso.
3. **Nenhum cobre tudo.** O uso real é combinação: app offline de rota + Gronze web para cama/telefone (sem offline, sem PT) + WhatsApp para reservar. A abertura real é a **junção**: preparação PT-BR desde o Brasil + guia offline com GPS e albergues verificados com WhatsApp pronto + plano anti-lotação do Ano Santo + preço único em R$/Pix nas lojas com prova social. Ver `docs/02-concorrentes-benchmark.md`.
4. **O mercado é grande em gente e pequeno em dinheiro de app.** 530.987 Compostelas em 2025; ~570 mil até nov/2026; a Xunta estima >800 mil caminhantes em 2026 e fala em superar 1 milhão de peregrinos em 2027 (caminhantes estimados, **não** Compostelas — não há projeção oficial de Compostelas). Mas o núcleo guia+mapa+albergues está ancorado em **€0–€5 pagamento único**. Só BR+PT (31,2 mil Compostelas em 2025) é negócio pequeno mesmo otimista; ES/EN são necessários para escala.
5. **Strava não pode ser o núcleo.** Termos atuais (a reconfirmar): exibição só ao próprio usuário, cache ≤7 dias, sem analytics/social e **sem IA sobre dados Strava**, revisão discricionária acima de 10 atletas. **Apple HealthKit é a integração do MVP** (local-first, sem aprovação de terceiro); Strava entra como beta fechado/importação opcional.
6. **"Xacobeo 2027" é marca registrada da Xunta** — uso exige licença. Não usar no nome/logo. "Caminho de Santiago" é descritivo/genérico: serve como descrição, não como marca forte. Favoritos de nome: **Romavia, Flechavia, Andarvia** (sinal de busca web apenas; falta busca formal).

## Recomendação do PO

**Posicionamento:** o companheiro do peregrino brasileiro/português de primeira vez — e, em ES/EN, de qualquer iniciante — que junta *preparação desde casa* com *guia offline confiável no caminho* e *plano anti-lotação para o Ano Santo*. Não competir em "mais rotas" (Buen Camino tem 45–51) nem em "mapa grátis" (Ninja/Gronze): competir em confiança verificada (contato/preço com data), preparação e decisão (qual caminho, quantos km/dia, onde durmo, plano B).

**MVP enxuto (detalhe em `docs/04-mvp-e-backlog.md`):**
- Rotas profundas, não largas: Francês (Sarria→Santiago em destaque), Português Central e da Costa (Porto/Tui→Santiago), Inglês (Ferrol) e Primitivo em segunda vaga.
- Offline-first de verdade: rota, etapas, albergues com telefone/WhatsApp 1-toque e "verificado em", testado em modo avião.
- Preparação: onboarding de perfil/tempo/orçamento → recomendação de caminho e etapas; plano de treino progressivo 8–12 semanas com HealthKit (passos/distância/workouts) e registro manual; sem conselho médico.
- Menu de serviços que você pediu: Correos Paq Mochila e transporte privado, compras/equipamento, credencial, Compostela/encerramento, saúde/emergência 112 offline.
- Idiomas do MVP: **PT + ES + EN** (ordem de mercado ES→EN→PT; PT é o diferencial e a língua de origem). IT/DE/FR depois.
- Modelo: núcleo grátis + pagamento único baixo por temporada/Camino (âncora €5–9; Brasil em R$ com Pix via loja) + receita adjacente transparente (afiliados) testada depois. Sem assinatura, sem paywall predatório.
- Site: planejamento, conteúdo SEO por rota/etapa, conta opcional; app iPhone: offline, GPS, HealthKit. Android: decidir (ver decisões) — o mercado é majoritariamente Android na Espanha/Brasil, e os concorrentes são multiplataforma.

## Documentos

| Doc | Conteúdo |
|---|---|
| `docs/01-ano-jacobeo-2027-e-mercado.md` | Ano Santo, números 2023–2026, rotas/nacionalidades, tamanho honesto de mercado |
| `docs/02-concorrentes-benchmark.md` + `docs/02-matriz-concorrentes.csv` | 19 apps, rubrica /50, copiar/evitar/abertura |
| `docs/03-experiencia-do-peregrino-e-menu.md` | Jornada antes/durante/depois, arquitetura do menu, telas iPhone + site |
| `docs/04-mvp-e-backlog.md` | MVP, fases até jul/2027, fora de escopo, critérios de sucesso |
| `docs/05-dados-rotas-e-albergues.md` | Fontes, licenças, pipeline de verificação de contatos |
| `docs/06-integracoes-strava-apple-health.md` | O que as APIs permitem de verdade e o desenho sem conselho médico |
| `docs/07-nome-marca-e-idiomas.md` | 12 nomes, sinais de disponibilidade, marca Xacobeo, ordem de idiomas |
| `docs/08-monetizacao-e-divulgacao.md` | Preço, afiliados com transparência, canais BR/PT e internacionais |
| `docs/09-riscos-e-decisoes.md` | Riscos e decisões que são suas |

## Decisões pendentes (suas)

1. **Android no MVP ou iPhone primeiro?** Você pediu iPhone + site; a evidência de mercado (concorrentes multiplataforma, Android dominante em ES/BR) recomenda pelo menos PWA/Android logo após. Custo de oportunidade é seu.
2. **Nome:** Romavia, Flechavia ou Andarvia (ou outro) — antes de qualquer gasto, busca formal EUIPO/OEPM/INPI + domínios.
3. **Preço no Brasil:** ancorar contra R$ 147 do Meu Caminho (pacote preparação) ou contra €0–5 dos guias? Recomendação: núcleo grátis + único ~R$ 29,90–49,90/temporada, testando.
4. **Escopo de rotas do MVP:** 4 rotas profundas (recomendado) ou mais rotas rasas?
5. **Strava:** autorizar beta fechado e submissão cedo à revisão, sabendo das restrições? Recomendação: sim, sem depender dele.
6. **Parcerias:** abordar associações de peregrinos BR/PT (credencial, divulgação) e negociar licença Gronze ou construir base própria verificada (recomendado: base própria; Gronze só benchmark).
7. **Empresa/contas:** você já tem CNPJ ME/LTDA e conta PJ em dólar; faltam domínio, contas de organização Apple/Google e consistência razão social/endereço/D-U-N-S (mesmo Sprint 0 do projeto GLP-1 — reaproveitar).

## Próximo passo recomendado

Semana 1: decidir nome (busca formal) + Android sim/não + preço-âncora; hands-on dos 5 concorrentes principais em modo avião (roteiro curto, mesma tarefa); e protótipo clicável da jornada "escolher caminho → plano de etapas → onde durmo" para testar com 5 peregrinos BR/PT antes de codificar o guia completo.
