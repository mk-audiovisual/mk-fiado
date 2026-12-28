# MK Fiado — pacote de publicação v3 (cadastro do cliente + mensalidades + API só no Admin)
Repositório mk-audiovisual/mk-fiado, branch main, domínio fiado.mkaudiovisualoficial.com.br.
Atualizar no repo: index.html, sw.js, RESUMO.md na raiz e apresentacao/index.html.
- Primeiro cadastro é do cliente: loja, nome, ícone/logo, responsável, WhatsApp, Pix e horários
  de cobrança (manhã/tarde). Concluir o cadastro inicia o teste grátis de 2 dias.
- Depois do cadastro, configurações travadas para o cliente: ele usa o fiado e tem a aba
  Mensalidades para contratar o plano oficial (inclusive na tela de trava). Só a Administração
  MK altera configurações e pode reabrir o cadastro para o cliente corrigir (concluir trava de novo,
  sem reiniciar o teste).
- Todas as informações da API oficial do WhatsApp ficam só dentro da Administração MK
  (situação, número dedicado, IDs, modelo aprovado, observações). Nada de API na vista do
  cliente nem na apresentação de venda. Token não é guardado no aparelho.
- Mantido: cobrança 2x/dia com pop-up nos horários, pausa por posição, recibo PDF com logo,
  Aprenda comigo em vídeo dentro do sistema, apresentação de venda separada em /apresentacao/,
  trava após 2 dias com WhatsApp do Claudinho (11) 93932-9761, planos Básico R$ 97/mês e
  Automático R$ 197/mês (300 cobranças), pacotes 200/R$ 49,90, 500/R$ 99,90, 1.000/R$ 179,90.
  Solicitação do cliente registra pedido pendente e abre o WhatsApp do Claudinho; só a MK libera.
Dados: locais no aparelho (offline + fila local + backup exportável); sem sincronização entre
aparelhos nesta versão. Quem já tinha loja cadastrada na v2 entra como cadastro concluído.
