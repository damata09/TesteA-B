# Teste A/B — OfficeSupply Online

Projeto de teste A/B para otimização da página de produto (PDP) do *Kit Escritório Premium Clássico*, desenvolvido como entrega da P2 da disciplina de Experiência do Usuário — Fatec Cotia, 2026.

---

## Estrutura dos arquivos

```
product-page-control/
├── index.html                  # Ponto de entrada — redireciona para A ou B (50/50)
├── product-page-testeA.html    # Versão A (Controle)
├── product-page-testeB.html    # Versão B (Variante)
├── style-control.css           # Estilos da Versão A
├── style-variant.css           # Estilos da Versão B
├── DOCUMENTACAO-TESTE-AB.md    # Documentação completa do teste
├── img001.jpeg                 # Imagem do produto
└── mouse.jpg                   # Imagem de produto relacionado
```

---

## Como rodar localmente

1. Clone ou extraia os arquivos do ZIP
2. Abra `index.html` no navegador
3. O sistema sorteia automaticamente a versão A ou B e redireciona

Para acessar uma versão específica diretamente:
- **Controle (A):** abra `product-page-testeA.html`
- **Variante (B):** abra `product-page-testeB.html`

> A versão sorteada fica salva no `localStorage` (`ab_test_kit_premium_version`) para consistência entre visitas. Para mudar, limpe o localStorage do navegador.

---

## Diferença entre as versões

| | Versão A — Controle | Versão B — Variante |
|---|---|---|
| Layout | Padrão | Visual aprimorado |
| Prova social | Não | Avaliação 4,8★ / +2.300 avaliações |
| Ancoragem de preço | Não | Preço original riscado + economia |
| Urgência | Não | ⚡ Apenas 12 unidades restantes |
| CTA | "Adicionar ao Carrinho" | "Garantir Meu Kit Premium" |
| Selos de confiança | Não | Garantia 90 dias, frete grátis |

---

## Tecnologias

- HTML5 + CSS3 (sem frameworks)
- JavaScript puro (distribuição A/B via `localStorage`)
- Compatível com eventos do Google Analytics 4 (`gtag`) e Microsoft Clarity

---

## Documentação completa

Veja `DOCUMENTACAO-TESTE-AB.md` para hipótese, métricas, configuração do teste e análise de resultados.
