# IST Timer · PET Gat 01

Cronômetro de foco/pausa em HTML/CSS/JS puro (sem build, sem dependências) — pronto para deploy estático na Vercel.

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
- Três modos: Foco (25 min), Pausa curta (5 min), Pausa longa (15 min) — minutos editáveis direto no atributo `data-minutes` de cada botão em `index.html`.
- Dial circular com marcações estilo cronômetro e progresso animado.
- Atalhos de teclado: `Espaço` inicia/pausa, `R` reinicia a sessão atual.
- Contagem de sessões de foco do dia, salva no `localStorage` do navegador (por dispositivo).
- Aviso sonoro simples ao concluir uma sessão.

## Próximos passos sugeridos
- Trocar o nome/número do grupo no cabeçalho (`PET Saúde Digital · Gat 01`) se precisar reaproveitar para outra turma.
- Adicionar favicon e Open Graph image para compartilhamento.
- Se quiser sincronizar sessões entre dispositivos, trocar o `localStorage` por um backend (ex.: Supabase, que você já usou no projeto de certificados).
