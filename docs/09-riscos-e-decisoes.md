# 09 — Riscos e decisões

Checagem: 2026-12-31. Riscos ordenados por dano provável, não por medo.

## Riscos

1. **Dado desatualizado com dano real.** Telefone errado, albergue fechado no inverno, preço defasado no Ano Santo, horário da Oficina/missa velho — peregrino na rua à noite. Mitigação: pipeline de verificação com data visível, degradação de registro vencido, links oficiais, reportar erro com moderação (doc 05). É o risco nº 1 e também o diferencial se bem feito.
2. **Timing.** A Porta Santa já abriu; concorrentes novos estão entrando para 2027 (PeregriNeo, Camino Mío, Pilgram). Atrasar para depois da primavera perde a vaga de planejamento; lançar apressado com dado ruim perde a confiança. Mitigação: MVP enxuto no 1º trimestre, rotas profundas, hands-on antes de codificar tudo.
3. **Marca e oficialidade.** "Xacobeo 2027" é marca da Xunta (licença obrigatória); "Caminho de Santiago" é descritivo e há app oficial; Ultreia/Suseia já ocupados. Mitigação: nome próprio (Romavia/Flechavia/Andarvia), busca formal antes de gastar, nunca sugerir oficialidade, nunca prometer credencial/selo/Compostela.
4. **Licenças de dados.** Gronze/Wise/Buen Camino não reutilizáveis; ODbL e CC BY-SA têm share-alike; tiles OSM têm política própria. Mitigação: camadas separadas por licença, base própria verificada, parecer jurídico ES/UE+BR antes do lançamento.
5. **Lojas e plataformas.** HealthKit tem regras estritas (privacidade, sem publicidade com saúde); Strava tem revisão discricionária e restrições duras (cache 7 dias, sem IA/social); Android fora do MVP exclui a maioria ES/BR. Mitigação: HealthKit local-first, Strava como beta opcional, decisão Android explícita e cedo.
6. **Saúde e regulação.** Preparação que vire conselho médico (score de prontidão, previsão de lesão, FC como prescrição) cruza para dispositivo médico (MDR/ANVISA) e pode machucar gente. Mitigação: linguagem de bem-estar, disclaimers com advogado, encaminhamento a profissional, 112 offline.
7. **Sazonalidade pós-2027.** O próximo Ano Santo é 2032; receita e atenção caem depois de 2027, mas anos comuns já superam Anos Santos antigos e setembro continua pico. Mitigação: custo de verificação sustentável sem pico, ES/EN para escala, não contratar estrutura de Ano Santo permanente.
8. **Economia do nicho.** Âncora €0–5 e concorrente BR a R$ 147 fora das lojas; conversão paga incerta; receita adjacente sem taxas verificadas. Mitigação: núcleo grátis + único baixo + afiliado transparente testado; tratar como negócio de nicho, validar disposição a pagar no protótipo antes de construir tudo.
9. **Promessas indevidas.** Reserva em albergue público, cama garantida, botafumeiro, Compostela a partir de Vigo/Lugo ou em e-bike, estoque em loja. Mitigação: copy revisada contra as regras oficiais datadas; "confirmar" com link onde a fonte diverge.
10. **Dependência de terceiros.** Sem API oficial de albergues/rotas, sync é download de página pública dentro dos termos — frágil a mudança de formato. Mitigação: ingestões versionadas, fallback manual, proveniência por registro.

## Decisões que são do Gabriel

1. **Android no MVP?** Pedido original: iPhone + site. Evidência: concorrentes multiplataforma, Android dominante em ES/BR. Recomendação PO: iPhone + site no MVP só se Android/PWA offline entrar logo em seguida (fase 2); se o orçamento permitir um código multiplataforma desde o início, melhor. Custo de oportunidade é seu.
2. **Nome:** Romavia, Flechavia, Andarvia ou outro — e autorizar busca formal de marca/domínio antes de qualquer gasto.
3. **Preço-âncora no Brasil:** R$ 29,90–49,90 único/temporada (recomendado) vs competir com os R$ 147 do Meu Caminho como pacote premium de preparação.
4. **Escopo de rotas:** 4 rotas profundas (recomendado) vs mais rotas rasas para parecer completo.
5. **Strava:** beta fechado + submissão cedo à revisão, sabendo que não pode ser núcleo nem alimentar IA/social. Recomendação: sim.
6. **Base de dados:** construir verificação própria (recomendado) vs negociar licença Gronze; abordar associações BR/PT como parceiras de divulgação/credencial.
7. **Empresa e contas:** reaproveitar CNPJ ME/LTDA e conta PJ em dólar; decidir domínio e abrir contas de organização Apple/Google (D-U-N-S, consistência de razão social/endereço) — mesmo Sprint 0 do GLP-1.
8. **Ambição:** negócio de nicho sustentável com ES/EN, ou projeto de comunidade/missão com receita secundária? A resposta muda preço, escopo e ritmo — e é legítima qualquer uma, desde que explícita.

## O que não decidir ainda

Coach com IA, comunidade própria, reserva transacional, Apple Watch, IT/DE/FR e rotas de nicho esperam validação do MVP. Registrar como backlog (doc 04), não como promessa de lançamento.
