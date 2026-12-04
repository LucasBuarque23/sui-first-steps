# Fatos para o conselho (fontes: memo 2027 do Lucas, Sales Playbook v0.5 de 19/11, Playbook de Prospecção v1.2 de 03/12, pesquisa na web)

Tudo em português. `(sem fonte)` = o documento admite que não tem o dado. Os conflitos entre documentos estão marcados com CONFLITO.

## 1. Onde a empresa está (memo, dez/2026)
- 20 empresas entre usando e em implantação: 12 usando (Galeteria DuChiquinho e Diva do Café já pagando; Effó, Padoca Miss Light, Araçá, Nana, Yozzy Ponta Negra, Paneer Tirol, Premium Açaí, Amigão Lanches, Lord Chicken, Sostô) e 8 em implantação (Insano's 2 unidades, Champions League, Whale Cafés, Caroli Doces, Belle Gelato, Tocha Kebab, WF Frutas, Elis Pâtissier). Nenhum outro pagante confirmado. Quatro testes venceram sem cobrança (Padoca, Effó, Nana, Premium Açaí): os donos não divulgam o cartão.
- Antes: 1 cliente pagante e usando em algum ponto de 2026. Meta interna de 40 empresas até 30/11 não veio; passou para 40 até o fim de dezembro (hoje 20 = 50%). O Playbook v0.5 já dizia checkpoint "realista" de 25 até 30/11.
- Uso: registros de uso 411 → 636 (+55%) e selos validados 105 → 326 (3x), de outubro para novembro. As empresas que já usavam em outubro CAIRAM 10,5% no uso; o crescimento veio das novas. Effó, Padoca, Lord Chicken e Sostô somam 78% dos registros. "Registro de uso" é selo validado ou ponto creditado, não uma compra.
- Só 23% dos clientes finais voltam. Em novembro 42 clientes voltaram (10 depois de mais de 30 dias).
- Implantação: 24 dias em média do sim ao primeiro uso; ~120 min do nosso time por implantação (estimativa). 18 empresas cadastradas na base antiga nunca usaram. Meta 2027: 72 h, 30 min, 0.
- Direct (11/11 a 01/12): 557 conversas, 78 responderam (14%), 14 com resposta automática, 21 visualizaram sem responder, 456 sem resposta. Cerca de 20 conversas esperando resposta em 02/12. Cerca de 1 em 6 conversas com resposta humana virou cliente (98 conversas, set a dez).
- Indicação: 14 leads vieram de 2 clientes (Lord Chicken e Padoca); só pedimos indicação uma vez.
- Receita de novembro, terceiro recurso do Pro e limites de envio da Apple e do Google: sem fonte. Caixa e runway: sem fonte.

## 2. Provas citadas
- Lord Chicken: R$ 3.160 em compras carimbadas, só 1 cartão completado, brinde de R$ 19,90, "R$ 159 em vendas por R$ 1 de brinde". Atenção: só 1 resgate até agora, então a razão está inflada pelo pouco resgate.
- Galeteria DuChiquinho (auditoria de 17/09): 198 clientes, 83% de adesão, 612 selos, 14 resgates, R$ 168 em prêmios, R$ 15.300 de receita de fidelidade, ROI 9.007%. CONFLITO: calculado com ticket R$ 25; registros posteriores citam R$ 35 a 38 e nunca foram reconciliados. Depois (17/11): 648 selos, 32 cartelas completas.
- Padoca da Misslight: R$ 5.650 em 113 selos em 40 dias, 70,3% de recompra, mas só 45 CPFs (abaixo dos 60 da garantia).
- Effó: de 4 cadastros para 121 pessoas em poucos dias (display no balcão, a dona divulgou). Caso "João Maria": 1 cliente indicou 24 amigos, 17 viraram pagantes, R$ 3.205.
- "Goal Gradient" medido em 470 retornos: intervalo de volta cai de 7 dias (até o 5º selo) para 2 dias (10º selo). Pesquisa com 285 usuários: 99,3% recomendam.
- Nenhuma loja da safra de outubro/novembro bateu 60 CPFs em 30 dias; a garantia "60 clientes ou +30 dias grátis" daria mais um mês grátis a lojas saudáveis. Revisão marcada para 07/12.

## 3. Produto
- Playbook v0.5 diz que JÁ estão no ar: cartão personalizado na Apple e Google Wallet, até 3 push/dia por carteira a custo R$ 0, Nearby (lembrete a 2 km da loja), relatório diário às 18h no WhatsApp do dono (6 lojas). Fluxo de adesão em 4 cliques. Fila nativa da Wallet entregou 99,3% dos disparos (135 de 136).
- CONFLITO: o memo apresenta "mensagem pela Wallet" como a grande novidade de 2027 e diz que os limites de envio da Apple e do Google ainda precisam ser confirmados. Falta separar: o que já existe (push de selo, Nearby) e o que seria novo (mensagem de campanha do lojista, vendida no Pro, "quase obrigatório" no cadastro).
- Problemas técnicos registrados em 17/11: 319 disparos de mensagens parados em `queued` e 86 eventos `messaging.cost_rate.missing` (fila de mensageria travada). 7 lojas com `daily_stamp_limit = 50` (deveria ser 1 a 3). Um deploy às 12h26 derrubou o sistema durante o almoço de um cliente.
- Fluxo V2 entra em produção em 15/12 (estimativa, a confirmar com o Gabriel).
- Módulo de delivery em janeiro (QR no pedido impresso). O Playbook diz que o código de uso único para delivery e o carimbo físico 3D (NFC) estão em teste, sem data.
- Segunda marca enxuta para mercado internacional: ainda em brainstorm.

## 4. Preço e oferta
- Oferta atual (Playbook de Prospecção v1.2): 30 dias grátis, kit e implantação por nossa conta, depois R$ 99,90/mês (tabela R$ 229,99). "Cancele quando quiser."
- CONFLITO de planos: Playbook v0.5 define Free / Pro R$ 129,90 (promo R$ 99,90 por 1 ano, depois R$ 129,90; tabela R$ 229) / Max (5 lojas, -30% no ano 1), e diz que o Free pós-trial trava a base (só o 1º nome) e limita a 1 recompensa. O memo propõe Plus R$ 99,90 e Pro R$ 199,90 (Pro = Plus + mensagens pela Wallet, reativação, Nearby). Hoje há quem pague R$ 120, R$ 129,90 ou R$ 229,90.
- O playbook antigo manda NÃO enviar link de pagamento antes dos 10 primeiros selos validados.
- Concorrentes citados: Takeat (cashback só no plano de R$ 549/mês, exige trocar o PDV), Repediu (a partir de R$ 389/mês, repassa o custo de mensagem), Stampy (R$ 49,90/mês, só cartão digital, sem kit nem CRM).
- Kit: placa de acrílico A6 + adesivos de mesa, feitos e enviados por nós, 2 templates padrão. Custo do kit por cliente e margem: sem fonte.

## 5. Comercial
- Protocolo: 100 abordagens por dia (bot prepara à noite, Lucas aprova e envia). Etapas: abordagem → resposta em 24 h → prévia do cartão → visita → teste aceito → kit entregue → primeiro selo → pagamento.
- O que travou: retomadas genéricas (cerca de 20 iguais em 24/11 quase sem resposta), perguntas abertas, preço mudando a cada conversa. O que funcionou: prévia + oferta + visita com dia e hora; foto do kit de outro cliente.
- Gustavo Lourenzo (SP) quer revender: taxa de implantação para ele, mensalidade para nós. Pode antecipar São Paulo, mas choca com "implantação por nossa conta".
- Taxa de contato por telefone medida: 25%. Aquecimento com curtida/comentário (teste A/B/C, 150 empresas): 0 respostas.
- ICP: alimentação diurna com recorrência semanal, ticket R$ 25 a 60, 1 a 3 unidades, dono respondendo o Direct. Bar noturno e delivery puro: baixo fit. Estética: segmento secundário.

## 6. Time e capacidade
- Lucas: CEO, vende, implanta, faz visitas, aprova mensagens, estuda (mestrado; janela noturna de visitas 17h30 a 19h15 em risco). André, Célia, Gabriel destinatários do memo. O playbook cita também Tito, Karen, Letice. Horas e custos: sem fonte.

## 7. Contexto de mercado (pesquisa na web, dez/2026; não achei previsão específica de 2027)
- 88,3% dos brasileiros participam de ao menos um programa de fidelidade; mais da metade em até três (ABEMF, via Mercado & Consumo). Tendências para 2026: loyalty vira plataforma de relacionamento, gamificação (missões), personalização com IA, flexibilidade de resgate. https://mercadoeconsumo.com.br/06/02/2026/noticias-varejo/conexao-emocional-e-flexibilidade-as-principais-tendencias-dos-programas-de-fidelidade-para-2026/ · https://gironews.com/opinioes/loyalty-2026-fidelizacao-no-brasil-migra-para-experiencia-e-proposito/
- Bares e restaurantes: Abrasel projeta R$ 540 bi em 2026 (+9% sobre R$ 495 bi de 2025). Nordeste lidera: vendas de agosto +10,3% contra +7,4% do Brasil. Para 2027 a Abrasel espera consolidação, sem salto; pressão de custos sobre margens. Eventos em 2027: Copa do Mundo Feminina no Brasil (jun/jul), Salão Abrasel Nacional no Recife (agosto). https://abcdoabc.com.br/bares-e-restaurantes-faturamento-540bi-em-2026 · https://gironews.com/food-service/bares-e-restaurantes-projetam-faturamento-de-r-540-bi-em-2026/ · https://paraibabusiness.com.br/turismo-deve-faturar-quase-r-300-bilhoes-em-2026-com-bares-e-restaurantes-entre-os-destaques/ · https://movimentoeconomico.com.br/?p=129193
- Alimentação fora do lar projeta alta com concorrência de apps (Meio & Mensagem). https://www.meioemensagem.com.br/marketing/alimentacao-fora-do-lar-projeta-alta-com-concorrencia-de-apps
- Wallet: o Google limita a 3 mensagens com push por 24 h por passe e pode reduzir a cota se achar spam. Os limites da Apple não estão claros em fonte oficial; um guia de mercado diz que mensagens de marketing direto via push de passe são em geral restritas e que a notificação deve ter relação com o passe (atualização de pontos, loja próxima). Não achei dado de adoção de Wallet no Brasil. https://developers.google.com/wallet/retail/loyalty-cards/use-cases/trigger-push-notifications · https://help.passkit.com/en/articles/11905171-understanding-push-notifications-for-apple-and-google-wallet-passes
- WhatsApp Business API no Brasil (tabela de 01/10/2026, blogs de provedores): marketing cerca de US$ 0,0625 por mensagem (R$ 0,32 a 0,38); utilidade/autenticação cerca de US$ 0,0068 (R$ 0,035). Marketing exige opt-in e modelo aprovado. Provedores somam markup de 10% a 30%. https://chatmaxima.com/pt-br/whatsapp-api-pricing/brazil/
