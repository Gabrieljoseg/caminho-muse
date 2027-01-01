# 05 — Dados: rotas, albergues e serviços

Checagem: 2026-12-31. Notas completas em `../research/rotas-dados-servicos.md` (68 URLs). Isto é leitura de termos públicos, não parecer jurídico.

## Rotas (resumo)

| Rota | Partida clássica | Distância | Etapas | 2025 |
|---|---|---:|---:|---:|
| Francês | Saint-Jean; maioria **Sarria** (~114 km) | 763–790 km | 33–35 (5 de Sarria) | 45,6% |
| Português Central | Lisboa; Porto (~241–246 km); **Tui** (~116–119 km) | ~608–630 km | 25–28 / 10–12 / 6 | 19,0% |
| Português da Costa | Porto; A Guarda/Baiona/Vigo (~100 km) | ~259–280 km | 12–14 | 16,9% |
| Inglês | Ferrol (A Coruña sozinha não basta p/ Compostela) | 110–120 km | 5–6 | 5,7% |
| Primitivo | Oviedo | 306–315 km | 13–15 | 5,25% |
| Norte | Irún | 813–865 km ⚠️ | 32–39 | 4,05% |
| Via de la Plata/Sanabrés | Sevilha; Ourense nos ~105–116 km finais | ~960–1.000 km | 36–47 ⚠️ | 1,7% |
| Inverno / Fisterra-Muxía / Aragonês / Vasco / Mozárabe | Ponferrada / Santiago / Somport / Irún / rede sul | ver notas | — | nicho |

Distâncias divergem 1–5% entre guias: tratar como faixas. A maioria começa nos últimos ~100 km (Sarria 67% do Francês, Ferrol 96% do Inglês, Tui 41% do Central) — MVP otimiza Sarria/Tui/Ferrol/Porto sem excluir rotas longas. "Rota reconhecida" para Compostela é definição da Catedral/Oficina, não de qualquer track.

## Fontes e licenças

| Fonte | Comercial? | Condições |
|---|---|---|
| IGN/CNIG Espanha (tracks GPX/KML/SHP, WMS; dados FEAACS) | Sim, CC BY 4.0 | Atribuição obrigatória com produto/data; confirmar metadados do conjunto |
| Xunta de Galicia (caminodesantiago.gal / abertos.xunta.gal) | Sim, segundo aviso legal | Citar fonte, não desnaturalizar; ⚠️ alguns conjuntos citados como **CC BY-SA 4.0** — confirmar dataset a dataset |
| OpenStreetMap (ODbL) | Sim | Atribuição + share-alike da base derivada; tiles têm política própria (não usar tile.openstreetmap.org como CDN) |
| Gronze | **Não** sem consentimento escrito | Só benchmark/conferência manual; negociar licença se houver interesse |
| Wise Pilgrim / Buen Camino | **Não** (proprietário) | Sem API pública localizada |
| Registros turísticos autonômicos | Provavelmente sim (CC BY/BY-SA citados) | Mapear um a um (Galiza, Astúrias, Navarra, Castela e Leão…) |

Não foi localizada API pública oficial de albergues/rotas. Arquitetura: **camadas separadas por licença** (CC BY × CC BY-SA × ODbL × dados próprios verificados) para o share-alike não contaminar a base proprietária; atribuições visíveis em "Fontes e licenças" e no mapa. Validar com advogado (ES/UE + BR) antes de lançar.

Qualidade: OSM bom nas rotas principais espanholas, heterogêneo nas secundárias e fora da Espanha; POIs de albergue no OSM não são lista completa. Traçado oficial ≠ OSM; telefone/preço nunca vêm só do OSM.

## Albergues: tipos, preços, reserva

- **Público Xunta (Galiza): €10 fixos, sem reserva**, ordem de chegada, 1 noite, credencial. **Municipal:** €6–16, quase nunca reserva. **Paroquial/donativo:** donativo ou €5–16, referência justa ~€10 cama+ducha. **Privado:** tipicamente €15–20 (medianas: Francês €15, Português €17, Costa €20), reservável por **WhatsApp/telefone 1–2 dias antes** (fluxo dominante; Booking mais em cidades/primeira noite; direto costuma ser mais barato).
- O app não promete reserva onde ela não existe: mostra tipo + regra, botão WhatsApp com mensagem pronta, alternativa privada perto, alerta de gargalo.
- Risco central: estar no registro **não garante estar aberto hoje**; sazonalidade forte (minoria dos privados galegos abre o ano todo); telefone/preço/horário mudam. Contato é dado perecedouro.

## Serviços (conteúdo editorial datado, com link oficial)

- **Correos Paq Mochila:** reserva até 20:00 da véspera, coleta antes das 8:00, entrega até ~14:30–15:00 ⚠️ (páginas da Correos divergem), máx. 15 kg e 60 km/dia; baixa temporada só Sarria/Tui→Santiago, alta a partir de 15/03/2027. Correos não publica tabela: referências de terceiros datadas (ex. Sarria–Santiago €35 alta/€45 baixa) sempre rotuladas "consultado em [data], confirme na reserva". Privados ~€5–7/etapa (Pilbeo, Jacotrans, Caminofácil, Tuitrans etc.). Transportar mochila não invalida a Compostela; albergue público pode não aceitar mochila enviada.
- **Credencial:** papel, só de emissor autorizado (Catedral/Oficina, dioceses, paróquias, associações); ~€2; no Brasil via associações (ACASARGS, AACS-Brasil etc. — preços nas notas, confirmar). Existe credencial digital oficial (2021), mas guias recomendam papel; app de terceiro **não** se apresenta como credencial oficial nem promete selo válido — diário pessoal rotulado como não oficial + link para o oficial.
- **Compostela:** 100 km contínuos a pé/cavalo ou 200 km de bicicleta numa rota reconhecida terminando em Santiago; 2 carimbos/dia no trecho; registro prévio online com código/QR; entrega só presencial; certificado de distância opcional €3. Pontos fronteiriços (Vigo/Lugo ~99–101 km) sem promessa de elegibilidade. Horário da Oficina conflitante nas fontes (10–18 vs 9–19) — publicar só com link oficial.
- **Missas/botafumeiro:** 7:30/9:30/12:00/19:30; botafumeiro só em ~12 solenidades ou encomenda — nunca prometer fora disso.
- **Compras/saúde:** Decathlon (incl. City em Pamplona/Santiago) e lojas locais como POI sem prometer estoque; itens críticos (mochila 30–40 L ≤10% do peso, calçado amaciado, bastões); bolhas/tendinite/calor, farmácia de plantão, **112**, seguro Schengen ≥€30 mil para brasileiros ⚠️ (confirmar norma em fonte oficial) e ETIAS/visto a verificar.

## Pipeline de atualização e verificação

1. **Fonte primária por camada:** traçados IGN+Xunta+OSM (proveniência por trecho, geometria original imutável + simplificada mobile); existência/localização de albergues via registros oficiais + OSM; **contato/preço/temporada em camada própria verificada**, nunca copiada de Gronze/Wise/Buen; regras/serviços editoriais datados com link oficial.
2. **Cadência:** pré-temporada (fev–mar) reverificação completa das rotas do MVP por mensagem padronizada + registro oficial; na temporada, mensal nos gargalos (últimos 100 km, vila de albergue único) e imediata por reporte; inverno marca explicitamente quem fecha.
3. **Sinalização:** card mostra `Telefone e preço verificados em 12/mar/2027 · contato direto` ou `Registro oficial da Xunta lido em 01/dez/2026 · abertura hoje não confirmada`. Separar três estados: **existe** × **contato confirmado** × **aberto hoje/tem cama** (só com dado em tempo real do próprio albergue). Preço sempre com temporada/ano. Registro vencido degrada visualmente ("não verificado há X meses — ligue antes"). Botão "reportar erro" em todo card, com moderação e nova data ao corrigir.
4. **Cobertura declarada por rota** (Galiza bem documentada; resto fragmentado; Portugal/França outras fontes) em vez de fingir totalidade.
