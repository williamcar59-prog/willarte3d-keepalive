# WILL Arte 3D — keepalive

Ping automático a cada 5 minutos em `https://willarte3d.vercel.app/api/ping`
para manter o projeto Supabase do catálogo **WILL Arte 3D** ativo (o plano
gratuito pausa depois de ~7 dias sem atividade).

- O `/api/ping` grava uma linha na tabela `keepalive` do Supabase
  (`rpc/keepalive_ping`), então cada ping conta como atividade de escrita.
- O agendamento é `2-59/5 * * * *` (a cada 5 min, fora dos minutos cheios
  :00/:30, que são os mais carregados no agendador do GitHub). O GitHub pode
  atrasar ou, raramente, pular um disparo; o cron diário da Vercel continua
  como reserva.
- O workflow confere `"ok":true` e `"gravou":true` na resposta.
- No dia 01 às 06h UTC o próprio workflow faz um commit em `keepalive.txt`
  para o GitHub não desligar o agendamento após 60 dias sem atividade.
- Este repositório não guarda nenhum segredo: a URL do catálogo é pública.

Arquivo do agendamento: `.github/workflows/keepalive.yml`.
