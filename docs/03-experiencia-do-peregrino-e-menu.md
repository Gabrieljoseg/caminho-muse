# 03 — Experiência do peregrino e menu

Princípio de desenho: o peregrino não quer "um app de trilhas"; quer responder, em cada fase, a três perguntas — **consigo? onde durmo? o que faço agora?** Tudo o que não ajuda nisso é enfeite. Persona principal: iniciante de trecho curto (Sarria/Tui/Porto→Santiago), frequentemente mulher, 18–65, motivação religiosa/mista, maio/setembro, celular Android ou iPhone, espanhol básico ou nenhum, medo de lotação no Ano Santo.

## Jornada

### Antes (meses a semanas) — "consigo? qual caminho?"
1. **Escolher o caminho:** onboarding curto (dias disponíveis, data, orçamento relativo, caminhada mais longa recente, dias/semana para treinar, preferência mar/interior, social/silêncio) → recomendação explicada de rota + partida + etapas (ex.: 5–7 dias → Sarria/Tui; 10–14 dias e mar → Costa desde o Porto; 30+ dias → Francês completo ou variante). Sempre mostrar a alternativa e o porquê, nunca um veredito fechado.
2. **Preparar o corpo:** plano progressivo 8–12 semanas (doc 06), com HealthKit/manual, mochila e calçado amaciado, marcos back-to-back. Linguagem de bem-estar, sem promessa de aptidão.
3. **Preparar a viagem:** credencial (onde obter no Brasil/Portugal/Espanha, associações), documentos/seguro Schengen, como chegar à partida (voo+transfer), orçamento R$/€, lista de mochila com peso-alvo ≤10% do peso corporal, frases em espanhol para albergue/farmácia.
4. **Reservar o que se reserva:** privados das primeiras noites e dos gargalos, transporte de mochila, com antecedência de Ano Santo; baixar rota+albergues offline e testar em modo avião ainda em casa.

### Durante (cada dia) — "onde durmo? o que faço agora?"
1. **Hoje:** etapa do dia (distância, desnível, perfil, fontes/farmácias, povoados intermediários), posição no track offline, km restantes, previsão do tempo quando houver conexão.
2. **Onde durmo:** albergues do povoado-alvo e alternativas ±5 km, por tipo (público sem reserva / privado reservável / donativo), preço com data de verificação, telefone/WhatsApp 1-toque com mensagem pronta em espanhol, plano B se encher. Nunca prometer cama.
3. **Serviços do dia:** transporte de mochila (etiqueta, horário de coleta), compras/farmácia, carimbos (lembrete de 2/dia nos últimos 100 km), diário/carimbos pessoais (não oficiais, rotulados).
4. **Segurança:** botão 112 + "onde estou" (coordenadas, km da rota, vila anterior/seguinte) offline; família opt-in com link, sem conta para o core.

### Depois (chegada) — "como encerro?"
1. **Encerramento:** sequência guiada — Obradoiro → registro online da Oficina (código/QR) → Compostela + certificado de distância (€3) → Misa del Peregrino (horários com link oficial, botafumeiro só nas datas garantidas) → guarda-volumes/envio de mochila/bicicleta → Fisterra-Muxía opcional.
2. **Memória e retorno:** resumo da jornada (etapas, km, carimbos pessoais), compartilhar sem expor localização em tempo real, convite para avaliar/reportar erros de dados (alimenta a verificação), próxima rota sugerida.

## Arquitetura de informação (o menu que você pediu)

Navegação principal (app): **Hoje · Caminho · Dormir · Preparar · Mais**. Site espelha a mesma estrutura para planejamento e SEO.

- **Hoje** — etapa atual/próxima, track offline, onde durmo hoje, carimbos do dia, alertas (lotação, desvio, clima).
- **Caminho** — rotas oficiais, etapas, perfil altimétrico, povoados, variantes, baixar offline, escolher/trocar caminho, plano por fases.
- **Dormir** — albergues por povoado (tipo, preço, contato, verificado em), favoritos, reservas feitas pelo usuário (registro manual), plano B.
- **Preparar** — escolher caminho (quiz), plano de treino + HealthKit, mochila/equipamento, documentos/credencial/seguro, orçamento, frases.
- **Mais (serviços)** — os itens que você nomeou, cada um com página própria:
  - **Correos e mochila:** Paq Mochila (como contratar, limites 15 kg/60 km, prazos, link oficial) + transporte privado por trecho.
  - **Compras:** onde comprar roupa/equipamento por cidade-etapa (Decathlon e lojas locais como POI, sem prometer estoque), o que comprar antes vs no caminho.
  - **Credencial e Compostela:** onde obter, regras atuais (100 km a pé/200 km bike, 2 carimbos/dia), registro online, encerramento/declarar chegada.
  - **Saúde e emergência:** bolhas/prevenção (informativo, com disclaimer), farmácia de plantão, 112, seguro.
  - **Igrejas e missas:** horários com fonte oficial datada, sem prometer botafumeiro.
  - **Configurações:** idiomas, offline baixado, fontes e licenças, privacidade, reportar erro.

Regras de UX inegociáveis: core sem conta; tudo o que é do dia funciona em modo avião; preço/contato sempre com data de verificação; espanhol de reserva pronto para copiar; fonte grande e contraste para sol/chuva; bateria é recurso escasso (GPS sob demanda, não contínuo por padrão).

## Telas principais

**iPhone:** onboarding de escolha (5 perguntas) → recomendação de caminho → plano de etapas editável → baixar offline → Hoje (track + etapa) → Dormir (lista + card do albergue com WhatsApp) → Preparar (treino da semana, HealthKit) → Encerramento (checklist da chegada). Widget/Live Activity de km restantes: depois do MVP.

**Site:** home por idioma (PT/ES/EN) → páginas por rota e por etapa (SEO: "Sarria a Santiago etapas", "albergues em Portomarín telefone") → planejador (mesmo quiz, sem HealthKit) → serviços (Correos, credencial, Compostela) → baixar o app. O site planeja e adquire; o app acompanha offline. Conta opcional sincroniza plano/favoritos; saúde nunca vai para o site por padrão.
