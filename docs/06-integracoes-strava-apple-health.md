# 06 — Integrações: Strava e Apple Health

Checagem: 2026-12-31. Notas em `../research/integracoes-nomes.md`. ⚠️ A leitura direta de developers.strava.com foi bloqueada na pesquisa; Strava vem de fontes secundárias recentes citando os documentos oficiais (vigência citada de 2026-06-01) — **reconfirmar nos URLs oficiais antes de codificar/assinar**.

## Strava: o que a API permite de verdade

- OAuth 2.0; escopos mínimos `activity:read` (+ `activity:write` só para publicar a etapa). Lê atividades (distância, elevação, tempo, FC, streams) e escreve atividades/uploads GPX/FIT/TCX. Webhooks preferíveis a polling.
- Tiers desde 2026-06-01 (segundo as fontes): começa com **1 atleta** (o dev), self-upgrade até **10**, acima disso revisão discricionária **sem SLA**; assinatura Strava paga do desenvolvedor é pré-requisito no Standard. Limites de taxa por 15 min/dia com HTTP 429.
- Restrições que moldam o produto:
  - **Exibição só ao próprio usuário** — sem feed social, ranking, leaderboard ou visão de grupo/treinador com dados Strava de terceiros.
  - **Cache máximo de 7 dias**; exclusões refletidas em 48h; revogação total em 30 dias. Sem arquivo histórico, índice ou analytics/agregação (nem anonimizada).
  - **IA proibida sobre dados Strava** — nada de treino, embeddings, RAG ou contexto de LLM, incluindo derivados/anonimizados. Se houver coach com IA, ele não lê atividades vindas do Strava; pipelines separados.
  - Branding oficial ("Connect with Strava", "Powered by Strava"), nunca "Strava" no nome/ícone, sem implicar endosso; não replicar o Strava.
- **Conclusão:** Strava é importação opcional e efêmera para o próprio peregrino e/ou exportação da etapa concluída. Nunca núcleo, nunca base histórica/social/de IA. App pago não parece proibido em si, mas a licença é revogável e a revisão discricionária — confirmar no Agreement oficial.

## Apple HealthKit: a integração do MVP

- Tipos relevantes: passos, distância caminhada/corrida, andares, energia ativa, workouts de caminhada/hiking (distância, FC, rota GPS, elevação), FC/FC de repouso, VO2 max (estimativa), sono, mobilidade. Fonte oficial: developer.apple.com/documentation/healthkit/data-types.
- Permissão fina por tipo e separada leitura/escrita, via folha do sistema, com purpose strings obrigatórias. O app não sabe se a leitura foi negada (retorna vazio) — UX precisa de estado "sem dados ≠ erro". Revogável a qualquer momento.
- **Só iOS/watchOS, no aparelho.** Não há API cloud da Apple Health; o site não acessa. Mostrar saúde no site exigiria o app enviar ao backend — decisão de privacidade, **não** padrão.
- Regras da App Store (Guideline 5.1.3): dados de saúde não podem ir para publicidade/marketing/data mining, não podem ser vendidos a brokers/anúncios, política de privacidade específica obrigatória, não escrever dados falsos/estimados, não guardar saúde pessoal no iCloud. Reconfirmar texto vigente antes da submissão.
- Apple Watch é a fonte rica (GPS+FC); iPhone sozinho conta passos/distância. Desenhar para os dois, sem exigir Watch.

## "Preparação" e "escolha do caminho" sem conselho médico

Padrão dos planos reais: **8–12 semanas, 3–5 caminhadas/semana, 1 longa progressiva, dias consecutivos (back-to-back) nas semanas finais, mochila progressiva, colinas, calçado amaciado, taper na última semana** (ex.: longa de 6–8 km a 24–26 km, mochila 0→7 kg).

Desenho proposto:
1. **Onboarding de prontidão** (auto-relato + dados opcionais): dias, data, orçamento relativo, caminhada mais longa recente, dias/semana para treinar, experiência, preferência mar/interior e social/silêncio. Restrições declaradas viram apenas "fale com um profissional" — sem diagnóstico, sem score clínico.
2. **Marco prático:** 2 dias seguidos na distância-alvo da etapa com a mochila real, registrando percepção de esforço e bolhas/dor como diário do usuário. Não interpretar FC/VO2 max como aptidão médica.
3. **Plano adaptativo por regras transparentes:** completou a semana, avança; faltou/doeu (auto-relato), repete/reduz. Nunca prometer "você está pronto/apto". Linguagem: preparação, consistência, conforto — não risco, lesão, tratamento.
4. **Mapeamento rota/etapas:** 5–7 dias iniciante → Sarria/Tui (~114–119 km, etapas de 15–20 km se condicionamento baixo); 10–14 dias e mar → Costa desde o Porto (12–14 etapas) ou Central desde o Porto (10–12); 30–35 dias → Francês completo com variantes de partida. Orçamento entra como estilo (municipal × privado, transporte de mochila, dias de descanso), sem inventar preço/dia.

Fronteira regulatória: o critério é o **uso pretendido** lido de marketing, telas e notificações. Bem-estar (manter/encorajar estilo de vida saudável) sem diagnosticar/tratar/prevenir doença fica fora de dispositivo médico; alegação de doença, alerta clínico ou orientação de tratamento cruza a linha — e disclaimer não salva alegação feita em outro lugar. UE (MDR) e Brasil (ANVISA) têm critérios próprios: validar com advogado regulatório antes de qualquer feature de risco/recuperação/FC anormal/sono/dor. Evitar score de prontidão clínica, previsão de lesão, zonas de FC como prescrição.

## Escopo recomendado

- **MVP:** HealthKit local-first opt-in (ler passos/distância/workouts; escrita opcional do treino feito no app), registro manual + GPS próprio como base universal, Strava só em **beta fechado** (até 10 atletas, assinatura do dev) com submissão de revisão cedo se a intenção for abrir. Site sem saúde.
- **Depois:** Strava público se aprovado e com compliance completo (branding, deleção 48h/30d, separação total de IA/analytics/social); Apple Watch app; Garmin e outros só avaliando termos equivalentes, sem presumir permissividade.
