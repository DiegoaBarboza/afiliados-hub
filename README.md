# Hub de afiliados — pré-venda (GitHub Pages, estático)

Página de pré-venda estática em inglês para os 2 produtos oficiais do plano:
`?offer=prodentim` (ProDentim, Nutra EUA, ~US$ 135/venda) e
`?offer=gohighlevel` (GoHighLevel, SaaS/IA, 40% recorrente).
Os textos dos produtos já estão embutidos no próprio `index.html` — não há
banco de dados nem servidor. O Supabase foi descartado (plano grátis só
permite 2 projetos e o Diego já tem 2); o log de cliques fica por conta dos
painéis de afiliado (GoHighLevel, Digistore24/ClickBank).

**Nada foi publicado, nenhuma conta foi criada e nada foi gasto.** Isto aqui é
só o kit pronto para revisão e deploy.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Página única de pré-venda (dinâmica por `?offer=`) |
| `supabase-setup.sql` | Tabelas `products`, `articles`, `click_logs` + RLS + INSERTs dos 2 produtos |
| `privacy.html` | Política de privacidade (inglês) |
| `affiliate-disclosure.html` | Aviso de afiliado FTC (inglês) |
| `README.md` | Este arquivo |

## O que falta (depende do Diego)

1. **Links de afiliado** — trocar os marcadores em `index.html` e no SQL:
   - `COLE_AQUI_SEU_LINK_PRODENTIM` (Digistore24 ou ClickBank) — **pendente**
   - GoHighLevel: **pronto** — `https://www.gohighlevel.com/?fp_ref=diego-alcides-e497f7` (conferido em 07/12)
2. **Hospedagem** — GitHub Pages, repositório `afiliados-hub` na conta do
   Diego. Grátis; domínio próprio pode ser apontado depois.
3. **Domínio + e-mail de contato** — trocar `contato@SEU_DOMINIO` em
   `privacy.html` e `affiliate-disclosure.html` por um e-mail real
   (só quando houver domínio próprio; no GitHub Pages o endereço inicial é
   `https://DiegoaBarboza.github.io/afiliados-hub/`).
4. **Payoneer** — criar/confirmar a conta para receber as comissões
   (Routing + Account Number dos EUA) e vincular em Digistore24/ClickBank.
5. **Google Ads** — criar a conta em modo Especialista (ainda não criada).
   Só anunciar depois do hub no ar e com as páginas de privacidade/aviso
   publicadas.

## Deploy (passo a passo)

1. No GitHub: crie o repositório público `afiliados-hub` e suba `index.html`,
   `privacy.html`, `affiliate-disclosure.html` e `README.md` na branch `main`.
2. Em Settings → Pages → Build and deployment → Source: Deploy from a branch
   → Branch: `main` / `(root)`. Salve.
3. Teste: abra `https://DiegoaBarboza.github.io/afiliados-hub/?offer=prodentim`
   e `.../?offer=gohighlevel`; confira título, bullets e CTA.
4. Clique no CTA do GoHighLevel e confirme que abre o site oficial com o
   parâmetro `fp_ref=diego-alcides-e497f7`.
5. Confira que `/privacy.html` e `/affiliate-disclosure.html` abrem.

## Próximo da fila (escala) — Kommo

Decisão do Diego (09/12): começar com **um só produto, o GoHighLevel**, validar
o funil e só depois escalar. A Kommo é o produto 2 da fila.

- O quê: CRM de vendas por mensagens (WhatsApp), ex-amoCRM, forte no Brasil.
- Comissão: 35% vitalícia por cliente, 50% após US$ 10 mil em vendas;
  100% na primeira venda.
- **Não tem link de afiliado**: é revenda pelo Portal do Parceiro — o parceiro
  vende, compra a assinatura com desconto e fica com a diferença, e dá o
  suporte básico ao cliente. Pode cobrar 100% por setup, treino e consultoria.
- Para entrar: cadastro gratuito no Portal do Parceiro + curso curto e teste
  com certificado.
- Por que depois: mais trabalho que afiliado puro (vender + atender), então
  só entra depois que o funil do GoHighLevel estiver validado.

## Avisos

- Não há nenhuma chave, senha ou link real neste kit — só marcadores.
- Não anuncie Nutra no Google Ads sem revisar a política de saúde/marca do
  Google: o plano não cobre esse risco e a conta pode ser suspensa.
- O hub não vende nada: ele só redireciona para o site oficial do produto.
