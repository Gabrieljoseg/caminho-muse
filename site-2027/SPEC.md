# SPEC — Site "Caminho de Santiago 2027"
Data ref: 2027-01-01. Dono: Gabriel (Recife). Guia pessoal, não oficial.
## Missão
Guiar 2 peregrinos de 1ª viagem: Recife→Porto (07/05/2027), Caminho Português a pé Tui→Santiago (10–15/05, ~115km guias/119 OSM), Pentecostes 16/05, carro Covadonga/León/Salamanca/Alba/Ávila→Madrid (17–19), Prado+Las Ventas 20/05, Segóvia opcional 21, volta 23/05 (Irlanda em aberto).
## Decisões
- Mapa: padrão do artifact mapa-dos-caminhos-de-santiago (OSM, rotas coloridas, fichas). Contrato: recebe etapas/lugares/etapa atual/categorias/lugar selecionado; avisa toque em etapa/lugar. Site inteiro funciona sem mapa (tudo em texto). Credencial=roxo; relíquias símbolo próprio.
- Tech: artifact web fullstack (estado compartilhado Gabriel+amigo, edição, progresso). Dados separados do código.
## Contratos de dados
- Etapa{dia,data,titulo,modo,km,horas,resumo,passos[{hora,texto}],dormir,alerta,pausas[]}
- Lugar{nome,categoria,dia,lat,lon,info,contato?,preco?,status:confirmado|estimativa|a-confirmar}
- Dever{fase,titulo,detalhe,link?,feito}
- Hospedagem{cidade,noite,nome,tipo,preco,quarto,tel,email,endereco,reserva,link,nota}
- ItemOrcamento{grupo,item,qtd,por:pessoa|dupla,moeda,eco,medio,base:pesquisado|estimativa,opcional,jaPago}
- Edições: 1 registro por item, validar armazenamento, comparar origem antes de sobrescrever, reenviar falha, não apagar digitação alheia, número pt-BR (6.200), salvar sem mudança não trava, rascunho preservado ao trocar dia.
## Telas
Jornada (etapa atual, anterior/próxima, régua dias, dia completo, contador km/115, credencial de brincadeira com aviso papel vale), Deveres do peregrino (título fácil de trocar, fases, progresso salvo), Roteiro editável (CRUD dias/passos, reordenar, restaurar), Orçamento (eco/médio, pessoa/dupla, câmbio editável, unitários editáveis+restaurar, subtotais, reserva 10%, equipamento separado, opcionais fora, tourada já paga fora, campos hotel Madrid/carro vazios privados), Hospedagem/contatos (copiar tel/email), Mochila maio/inverno, Comida, Malas, Roupas, Perfumes, Lembranças, Relíquias/santos, Carro, Documentos, Links oficiais, O que falta confirmar, Busca global. Menu com os 13 itens do prompt.
## Regras
Nunca reservar/comprar/cadastrar/enviar. Não inventar tel/preço/horário. Confirmado≠estimativa≠a confirmar. Rodapé guia pessoal não oficial. Sem nomes de terceiros (amigo/padres/Ivan), sem pedido/PDF/cartão/passaporte/reservas. Compostela≠indulgência; Porta Santa sozinha não basta. Relíquias 1º/2º grau não se compram; 3º grau objeto tocado. "Segundo a tradição". FSSPX sem polêmica + alternativa FSSP. Sem conselho médico além bolhas/hidratação/sol. Design Atlântico galego (névoa/granito/musgo/amarelo setas), sem visual genérico IA, celular 1º, ≥16px, alvos 44px, AA, foco visível, prefers-reduced-motion, teclado completo, Voltar funciona, sem overflow 360/390/1280, sem erro console, rota desconhecida não quebra. Offline após 1ª visita se hospedagem permitir. Aviso: publicar aberto expõe datas fora de casa.
## Agentes
Orquestrador; lacunas H; coerência datas/orçamento; construtor artifact; revisores independentes fatos/código/a11y/peregrino; correções via edit.
