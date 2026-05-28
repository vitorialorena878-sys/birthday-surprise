# 🎉 Birthday Surprise Page

Uma página interativa e animada para desejar feliz aniversário com estilo!

## ✨ Features

- 🎨 **Design Moderno**: Gradientes animados e cores vibrantes
- 🎭 **Animações Suaves**: Transições de slide, bounce e fade
- 🎵 **Música de Fundo**: Toca automaticamente quando você abre a surpresa
- 🎊 **Confete Animado**: Chuva de corações, emojis e confete caindo
- 📱 **Responsivo**: Funciona perfeitamente em mobile, tablet e desktop
- ♿ **Acessível**: ARIA labels e suporte a teclado
- 🔄 **Sem Vazamento de Memória**: Intervals são limpos automaticamente

## 🚀 Deploy no GitHub Pages

1. Vá até as **Settings** do repositório
2. Vá em **Pages** (no menu esquerdo)
3. Selecione **Deploy from a branch**
4. Escolha a branch **main** e pasta **/(root)**
5. Clique em **Save**

Sua página estará disponível em: `https://vitorialorena878-sys.github.io/birthday-surprise/`

## 📝 Como Customizar

### Mudar a Mensagem
Edite o arquivo `index.html` e procure pela seção `bloco-surpresa`. Modifique o texto conforme desejar.

### Mudar a Música
Na linha com `<source src="...">`, substitua a URL pela sua música preferida. Alguns serviços:
- Mixkit (sem copyright)
- Zapsplat
- YouTube para MP3 (cuidado com copyright)

### Mudar as Cores
Procure por `#ff477e` (rosa principal) e `#ffc2d1` (rosa claro) e substitua pelos códigos desejados.

### Mudar os Emojis
Altere os emojis na função `abrirSurpresa()`:
```javascript
animationIntervals.push(setInterval(() => criarElemento('🚀', 'confete'), 100));
```

## 🎯 Compatibilidade

- ✅ Chrome/Edge (últimas versões)
- ✅ Firefox (últimas versões)
- ✅ Safari (últimas versões)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 📦 Estrutura

```
birthday-surprise/
├── index.html      # Página principal
├── README.md       # Este arquivo
└── .gitignore      # Arquivos ignorados
```

## 💝 Melhorias Implementadas

✅ Corrigido typo "coneudo" → "conteudo"  
✅ Memory leak resolvido - intervals param após 8s  
✅ Animações mais suaves e profissionais  
✅ Música de qualidade  
✅ 5 tipos de emojis animados  
✅ Botão para repetir a animação  
✅ Design responsivo para mobile  
✅ Acessibilidade melhorada

---

**Aproveite a surpresa e tenha um feliz aniversário INCRÍVEL!** 🥳✨