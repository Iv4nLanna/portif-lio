# 🚀 Portfólio Criativo — Ivan Lanna

> Um portfólio não é um currículo. É a primeira impressão que vira conversa.

Este repositório contém o plano e a execução de um portfólio pessoal pensado para **chamar atenção em menos de 5 segundos** e **prender o visitante até o fim da página**.

---

## 🎯 A Ideia Central

A maioria dos portfólios de dev seguem o mesmo molde: foto + bio + lista de projetos + contato. Funcionam, mas somem na multidão.

A proposta aqui é diferente: tratar o portfólio como **uma experiência interativa**, quase um mini-produto. O visitante não "lê" o portfólio — ele **explora**, **brinca** e **descobre** quem eu sou através de pequenas interações memoráveis.

### Princípios

1. **Hero impactante em 1 frame** — sem precisar rolar pra entender quem sou.
2. **Cada projeto é uma micro-história** — problema → ideia → solução → resultado.
3. **Personalidade > Template** — animações, easter eggs e detalhes que mostram cuidado.
4. **Performance é parte do design** — site rápido demonstra competência técnica.
5. **Mobile first de verdade** — não só responsivo, pensado pra tela pequena.

---

## 🎨 Conceitos Visuais para Explorar

### 1. Terminal Interativo como Hero
Em vez de um título estático, abrir o site com um **terminal fake** onde comandos são digitados sozinhos:

```bash
$ whoami
> Ivan Lanna — desenvolvedor full-stack
$ skills --list
> Python, Go, React, Rust, ML...
$ projects --featured
> [carregando 3 projetos em destaque...]
```

O visitante pode digitar comandos de verdade depois (`help`, `contact`, `cv`).

### 2. Cards 3D com Tilt + Glassmorphism
Projetos exibidos como cartões que **inclinam seguindo o mouse**, com efeito de vidro fosco. Combina o moderno (glass) com o tátil (tilt).

### 3. Modo Dual: "Profissional" e "Caótico" definir se voce quer um profissional inovador e disruptivo, ou um profissional serio e alinhado corparativamente
Um botão troca entre dois temas radicais:
- **Profissional**: minimalista, sério, pra recrutadores.
- **Caótico**: cores vibrantes, animações exageradas, pra mostrar personalidade.

Recrutadores conservadores ficam confortáveis. Quem é curioso descobre o "modo divertido".

### 4. Scroll-Story (Storytelling Vertical)
A página inteira conta uma narrativa enquanto o usuário rola: do "início no código" até "o que faço hoje". Inspiração: sites de campanha tipo Apple.

### 5. Bento Grid de Projetos
Layout estilo **dashboard moderno** — quadrados de tamanhos diferentes, cada um com info diferente (GitHub stats, projeto destaque, último commit, etc.).

---

## ✨ Elementos que Chamam Atenção

| Elemento | O que faz | Por que funciona |
|---|---|---|
| **Cursor customizado** | Cursor vira ponto + halo que reage a links | Sensação de produto, não de site |
| **Hover magnético** | Botões "puxam" o cursor quando perto | Microinteração que vicia |
| **Texto que se monta** | Letras aparecem com efeito de scramble/typing | Cria expectativa nos primeiros 2s |
| **Easter eggs** | Konami code abre um mini-jogo, `?` mostra atalhos | Quem encontra, lembra |
| **Som opcional** | Hover/click com clique sutil (sempre toggle off) | Profundidade sensorial |
| **GitHub ao vivo** | Últimos commits/repos puxados via API | Mostra que estou ativo agora |
| **Spotify "tocando agora"** | O que estou ouvindo enquanto codo | Humaniza |
| **Modo "behind the scenes"** | Mostra o código-fonte de uma seção ao clicar | Meta + transparente |

---

## 🏗️ Estrutura Sugerida da Página

```
┌─────────────────────────────────────┐
│  HERO: terminal + nome + 1 frase    │  ← 5s pra prender
├─────────────────────────────────────┤
│  SOBRE: 3 cards (devs/ferramentas/  │  ← scanneable
│         o que busco)                │
├─────────────────────────────────────┤
│  PROJETOS: 3 em destaque + bento    │  ← o coração
│  grid com os demais                 │
├─────────────────────────────────────┤
│  STACK: ícones animados + tempo de  │
│  experiência em cada                │
├─────────────────────────────────────┤
│  TIMELINE: jornada visual           │
├─────────────────────────────────────┤
│  CONTATO: formulário + atalhos      │  ← CTA claro
│  (email/linkedin/github)            │
└─────────────────────────────────────┘
```

---

## 🛠️ Stack Recomendada

- **Framework**: Next.js 15 (App Router) — SSR, performance, SEO
- **Estilo**: Tailwind CSS + shadcn/ui — produtividade sem perder controle
- **Animação**: Framer Motion + GSAP (pra scroll triggers)
- **3D / WebGL** (opcional): React Three Fiber pro hero
- **Conteúdo**: MDX pra posts/projetos versionados no Git
- **Deploy**: Vercel — preview por PR, edge functions
- **Analytics**: Plausible ou Umami (privacy-first)

---

## 📋 Roadmap

- [ ] Definir paleta de cores e tipografia (font pairing marcante)
- [ ] Wireframe em low-fi (Excalidraw)
- [ ] Hero com terminal interativo funcional
- [ ] 3 projetos destacados com case study completo
- [ ] Bento grid para projetos secundários
- [ ] Modo claro/escuro + transição animada
- [ ] Easter eggs (konami, comandos secretos)
- [ ] Performance: Lighthouse > 95 em todas as métricas
- [ ] Acessibilidade: WCAG AA mínimo
- [ ] Deploy + domínio custom

---

## 💡 Inspirações para Estudar

- [bruno-simon.com](https://bruno-simon.com) — game 3D como portfólio
- [josh.comm](https://www.joshwcomeau.com) — storytelling + microinterações
- [rauchg.com](https://rauchg.com) — minimalismo extremo, bem feito
- [brittanychiang.com](https://brittanychiang.com) — clássico bem executado
- [pheralb.dev](https://pheralb.dev) — bento grid moderno

---

## 🎬 A Régua Final

Antes de publicar qualquer coisa, passar pela checklist:

- [ ] Em 5 segundos, dá pra saber **quem eu sou** e **o que faço**?
- [ ] Tem **pelo menos uma coisa** que vai fazer alguém comentar?
- [ ] Funciona perfeitamente no celular?
- [ ] Carrega em menos de 1.5s no 4G?
- [ ] Tem call-to-action claro pra contato?
- [ ] Eu mesmo abriria o site duas vezes só pra brincar?

Se a resposta da última for **não**, ainda não está pronto.

---

**Feito com café, curiosidade e muito `git commit --amend`.**
