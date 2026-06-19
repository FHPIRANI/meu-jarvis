# J.A.R.V.I.S — PWA App

Assistente de IA pessoal estilo Homem de Ferro, instalável como app no celular, tablet e computador.

---

## Arquivos incluídos

```
jarvis-pwa/
├── index.html      ← App principal (toda a interface + IA)
├── manifest.json   ← Configuração do PWA (ícone, nome, cores)
├── sw.js           ← Service Worker (modo offline)
├── icon-192.svg    ← Ícone 192×192
├── icon-512.svg    ← Ícone 512×512
└── README.md       ← Este arquivo
```

---

## Como publicar (obrigatório para instalar no celular)

O app precisa estar em HTTPS para funcionar como PWA. Opções gratuitas:

### Opção 1 — GitHub Pages (recomendado, gratuito)
1. Crie uma conta em https://github.com
2. Crie um repositório novo (ex: `meu-jarvis`)
3. Faça upload dos 5 arquivos (index.html, manifest.json, sw.js, icon-192.svg, icon-512.svg)
4. Vá em Settings → Pages → Source: Deploy from branch → main
5. Acesse: `https://seu-usuario.github.io/meu-jarvis`

### Opção 2 — Netlify (arrastar e soltar, sem conta obrigatória)
1. Acesse https://netlify.com/drop
2. Arraste a pasta `jarvis-pwa` inteira para a página
3. Pronto — você recebe um link HTTPS instantaneamente

### Opção 3 — Vercel
1. Acesse https://vercel.com
2. Importe o repositório do GitHub ou faça upload direto
3. Deploy automático em segundos

---

## Como instalar no celular (Android)

1. Abra o link do app no **Chrome para Android**
2. Toque no menu (⋮) → "Adicionar à tela inicial" ou "Instalar app"
3. Confirme — o ícone do JARVIS aparece na tela inicial
4. Abre como app nativo, sem barra do navegador

## Como instalar no iPhone (iOS)

1. Abra o link no **Safari** (obrigatório no iOS)
2. Toque em Compartilhar (□↑) → "Adicionar à Tela de Início"
3. Confirme com "Adicionar"

## Como usar no carro (Android Auto)

1. Instale o app no celular conforme instruções acima
2. Conecte o celular ao carro via USB ou wireless
3. No Android Auto, use "Ok Google, abrir JARVIS"
4. Ou adicione como app favorito no painel do Android Auto

---

## Funcionalidades

- ✅ Conversa com IA real (Claude/Anthropic)
- ✅ Voz: fala os comandos, JARVIS responde em voz
- ✅ Microfone: reconhecimento de fala em português
- ✅ Comandos rápidos (clima, hora, música, navegação)
- ✅ Link direto para Google Maps por voz
- ✅ Funciona offline (interface fica disponível sem internet)
- ✅ Ícone na tela inicial como app nativo
- ✅ Interface holográfica animada estilo Homem de Ferro

---

## Próximas integrações (Fase 2 e 3)

- Google Home: controle de luzes, câmeras, tomadas
- Gmail: resumir e redigir emails por voz
- Google Agenda: ver e criar eventos
- Google Drive: buscar e resumir documentos
