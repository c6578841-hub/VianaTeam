# VIANA TEAM — Site Oficial

Site completo em **Next.js 14 + TypeScript + Tailwind CSS + Framer Motion**, para a Viana Team,
especializada em otimização remota via AnyDesk.

## Como rodar localmente

```bash
npm install
npm run dev
```

Acesse `http://localhost:3000` para o site e `http://localhost:3000/admin` para o painel administrativo.

**Senha padrão do admin:** `vianateam2026`
Para trocar, crie um arquivo `.env.local` na raiz com:

```
NEXT_PUBLIC_ADMIN_PASSWORD=sua-senha-aqui
```

## Mapeamento final de imagens (revisado manualmente)

| Imagem original            | Usada em                                              |
|-----------------------------|--------------------------------------------------------|
| `image.png` (do ZIP)        | Hero (banner principal, seção 1)                       |
| `otimizacoespc.png`         | Banner da seção "Serviços Remotos" (Start FPS, Advanced FPS, Not Extreme, Pro Experience aparecem juntos nesta arte — por isso os 4 cards individuais usam ícones, e não repetem a mesma foto) |
| `config win.png`            | Card do serviço Config Windows                          |
| `overclock.png`             | Seção Overclock                                        |
| `content.png`                | Pack "FULL BY VIANA"                                   |
| `Cloud.png`                  | Pack "Cloud Optimizer"                                  |
| `Tewakes.png`                | Pack "Viana Tweaks"                                     |
| QR Code enviado separadamente| Usado em **todos** os modais de compra/pagamento        |

**Observações importantes:**
- O pack **Terminal Optimizer** foi **removido** do site, conforme solicitado.
- O pack **FPSPack V4** não tinha nenhuma imagem própria disponível (a única candidata,
  `otimizacoespc.png`, já foi usada no banner de Serviços). Por isso foi criado um **ícone
  original em SVG**, no estilo visual da marca (roxo neon), em vez de usar uma imagem
  genérica ou placeholder. Está em `components/Packs.tsx` (`FpsPackV4Icon`) — pode ser
  substituído por uma imagem real a qualquer momento, editando esse componente ou trocando
  por um `image:` no painel admin.
- A arte `content.png` traz o texto interno "TERMINAL OPTIMIZER" (nome do software retratado
  na imagem), mas por instrução explícita ela foi associada ao pack **FULL BY VIANA**. Vale
  conferir se isso é exatamente o que você queria antes de divulgar o site.

## Estrutura

```
app/
  layout.tsx        → fontes (Poppins/Inter), providers
  page.tsx           → monta todas as seções da home
  admin/page.tsx      → painel administrativo (login + edição)
components/
  Hero, Diferenciais, Servicos, Packs, Overclock,
  ComoFunciona, Faq, Depoimentos, Contato, Footer, Header
  PurchaseModal.tsx   → modal de pagamento PIX usado por todos os botões
  admin/              → painel administrativo
lib/
  data.ts             → conteúdo padrão (serviços, packs, preços, FAQ, depoimentos)
  store.tsx           → camada de dados (localStorage) — ver nota sobre Supabase abaixo
  purchase-context.tsx→ estado global do modal de compra
public/images/         → todas as imagens do projeto
```

## Painel administrativo

Permite editar, sem tocar em código:
- Chave PIX, link do Discord, link do WhatsApp
- Serviços remotos (nome, preço, badge, descrição, itens inclusos, resultado, CTA)
- Packs de otimização (nome, preço, imagem, descrição, recursos, CTA)
- Planos de Overclock
- Perguntas frequentes
- Depoimentos

As alterações são salvas no `localStorage` do navegador e refletem no site imediatamente.

### Sobre persistência de dados (Supabase)

O brief original pede Supabase como banco de dados. Como este ambiente não tem acesso a
internet nem a credenciais suas, a camada `lib/store.tsx` foi construída como uma
**interface isolada e trocável**: hoje ela lê/escreve em `localStorage`, mas as funções
`updateData` e `resetData` podem ser reescritas para chamar o Supabase (`supabase.from(...)`)
sem alterar nenhum componente da UI — todos os componentes já consomem os dados só através
de `useStore()`. Se quiser, no próximo passo eu implemento a integração real assim que você
tiver um projeto Supabase criado (URL + anon key).

## Tecnologias usadas

Next.js (App Router), React, TypeScript, Tailwind CSS, Framer Motion, lucide-react.
Fontes: Poppins (display) e Inter (texto), via `next/font/google`.
