# MK Fiado — pacote de publicação v4 (Mensalidades premium)
Repositório mk-audiovisual/mk-fiado, branch main, domínio fiado.mkaudiovisualoficial.com.br.
Atualizar no repo: index.html, sw.js, RESUMO.md na raiz e apresentacao/index.html (sem mudança nesta versão).
- Só mudou a página de Mensalidades, agora premium preto/dourado e feita para vender:
  título “Fiado esquecido é dinheiro perdido”, exemplo visual da mensagem de cobrança no
  WhatsApp, preço ancorado R$ 97/mês (menos de R$ 3,25/dia), selos de teste grátis de
  2 dias e sem custo escondido, Automático R$ 197/mês em destaque dourado “Mais completo”
  com benefícios e botão verde grande, Básico R$ 97/mês com botão dourado, pacotes extras
  com custo por cobrança (200 ≈ R$ 0,25, 500 ≈ R$ 0,20, 1.000 ≈ R$ 0,18) e selo
  “Melhor custo” no de 1.000, “Contratar leva 1 minuto”, benefícios, dúvidas frequentes
  e chamada final. A mesma página aparece nas mensalidades da tela travada.
- Preços, pedidos e liberação iguais aos da v3: Básico R$ 97/mês, Automático R$ 197/mês
  (300 cobranças), pacotes 200/R$ 49,90, 500/R$ 99,90, 1.000/R$ 179,90. Tocar registra o
  pedido pendente e abre o WhatsApp do Claudinho (11) 93932-9761; só a MK libera.
  Nada de API na vista do cliente.
- Mantido da v3: primeiro cadastro é do cliente (loja, nome, ícone/logo, responsável,
  WhatsApp, Pix e horários) iniciando o teste grátis de 2 dias; depois configurações
  travadas para o cliente e só a Administração MK altera (com reabrir cadastro para
  corrigir); informações da API oficial do WhatsApp só dentro da Administração MK;
  cobrança 2x/dia com pop-up nos horários, pausa por posição, recibo PDF com logo,
  Aprenda comigo em vídeo dentro do sistema, apresentação de venda separada em
  /apresentacao/, trava após 2 dias com WhatsApp do Claudinho.
- Cache do service worker: mk-fiado-v4.
Dados: locais no aparelho (offline + fila local + backup exportável); sem sincronização entre
aparelhos nesta versão.
