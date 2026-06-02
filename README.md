# 🤖 VendaBot Pro — Bot de Vendas

Interface de chatbot de vendas totalmente funcional, com visual moderno, emojis animados e vários comandos.

## 📁 Estrutura

```
salesbot/
├── index.html          ← Arquivo principal
├── css/
│   └── style.css       ← Estilos e animações
├── js/
│   └── bot.js          ← Lógica do bot e comandos
└── README.md
```

## 🚀 Como usar

1. Extraia o ZIP em qualquer pasta
2. Abra o arquivo `index.html` no navegador
3. Pronto! Nenhuma instalação necessária

## ⚡ Comandos disponíveis

| Comando        | Descrição                          |
|----------------|------------------------------------|
| `/produtos`    | 🛍️ Catálogo com cards de produtos   |
| `/precos`      | 💰 Tabela de preços atualizada      |
| `/promo`       | 🔥 Promoções e cupons de desconto   |
| `/pedido`      | 📦 Status do pedido em tempo real   |
| `/entrega`     | 🚚 Prazos e políticas de frete      |
| `/suporte`     | 🎧 Canais de atendimento            |
| `/pagamento`   | 💳 Formas de pagamento aceitas      |
| `/fidelidade`  | ⭐ Pontos e benefícios do programa  |
| `/ajuda`       | ❓ Lista completa de comandos       |

## 🎨 Funcionalidades

- ✅ Interface dark mode com grid animado
- ✅ Emojis animados e efeitos visuais
- ✅ Cards de produtos interativos com botão Comprar
- ✅ Indicador de digitação (typing indicator)
- ✅ Respostas rápidas (quick replies)
- ✅ Detecção de linguagem natural
- ✅ Painel lateral com estatísticas com contador animado
- ✅ Copiar cupom de desconto
- ✅ Efeito sonoro no recebimento de mensagem
- ✅ Toast notifications
- ✅ Barra de progresso do programa de fidelidade
- ✅ Timeline de status do pedido
- ✅ Botão para limpar chat
- ✅ Toggle de som
- ✅ Responsivo para mobile
- ✅ Zero dependências externas

## 🛠️ Personalização

Edite o arquivo `js/bot.js` para:
- Adicionar/remover produtos no array `PRODUCTS`
- Criar novos comandos no objeto `COMMANDS`
- Adicionar novas palavras-chave para linguagem natural em `NL_MAP`

---

Feito com ❤️ — VendaBot Pro
