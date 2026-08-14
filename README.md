# ISTime · Landing page

Página de apresentação do aplicativo **ISTime** — cronometragem de múltiplos testes rápidos de IST (HIV, Sífilis, Hepatite B, Hepatite C etc.) para profissionais de saúde. HTML/CSS/JS puro (sem build, sem dependências) — pronto para deploy estático na Vercel.

## Estrutura
```
ist-timer/
├── index.html     # página única (estilo + lógica embutidos)
├── vercel.json     # configuração mínima de deploy
└── README.md
```

## Rodar localmente
Basta abrir `index.html` no navegador, ou servir a pasta:
```bash
npx serve .
```

## Deploy na Vercel

**Opção A — CLI**
```bash
npm i -g vercel
cd ist-timer
vercel
```
Siga os prompts (projeto novo, sem framework/"Other").

**Opção B — GitHub + painel da Vercel**
1. Suba esta pasta para um repositório no GitHub.
2. Em vercel.com → "Add New Project" → importe o repositório.
3. Framework Preset: **Other**. Build Command e Output Directory podem ficar em branco (é um site estático).
4. Deploy.

## O que já está pronto
- Hero com headline, descrição e CTAs ("Baixar gratuitamente" / "Ver como funciona").
- Mockup de celular **interativo**: os timers (HIV, Sífilis, Hepatite B, Hepatite C...) contam o tempo de verdade a cada segundo, com botões de pausar/retomar, remover e adicionar novo timer — uma demonstração ao vivo do recurso principal do app.
- Grade de benefícios (vários timers simultâneos, precisão, simplicidade, segurança).
- Bloco "para quem é" com a lista de profissionais.
- Seção de download com botões para Google Play / App Store e um QR code decorativo (padrão gerado localmente, não é um código funcional).
- Rodapé com as mensagens da peça original e crédito ao PET Saúde Digital · Gat 01.

## Próximos passos sugeridos
- Trocar os links `href="#"` dos botões de loja pelos links reais do Google Play e da App Store assim que o app for publicado.
- Gerar um QR code real (apontando para a página ou para a loja) para substituir o padrão decorativo em `qrPattern`.
- Adicionar favicon e imagem de Open Graph para compartilhamento em redes sociais.
- Se quiser telas adicionais (ex.: "sobre o PET", "equipe"), dá para linkar a partir do menu superior.
