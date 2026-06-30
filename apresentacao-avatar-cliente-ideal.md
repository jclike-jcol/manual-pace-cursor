# Apresentação — Avatar / Cliente Ideal (CloserPace)

**Versão:** 1.2  
**Data:** 30/06/2026  
**Formato:** PowerPoint + preenchimento simultâneo no closerpace.com  
**Destino posterior:** Claude Cowork/Design ou ChatGPT (estrutura de slides + roteiro)

### Referências metodológicas

| Autor | Contributo |
|-------|------------|
| **JC Oliveira** | Metodologia **PACE** (Prospeção · Atendimento · Conversão · Empoderamento) |
| **José Carlos Pereira** | Autor de *Chegar e Vender* — referência de vendas complementar, **não** autor do PACE |

---

## 1. Contexto e objetivo da sessão

### O que vais fazer

Uma sessão **híbrida**:

| Canal | Função |
|-------|--------|
| **PowerPoint** | Tu explicas conceitos, exemplos, metodologia PACE e casos reais |
| **CloserPace** | Cada mentorando preenche o módulo **ao mesmo tempo**, etapa a etapa |
| **Sala / chat** | Partilha de 1–2 respostas por bloco para ancorar a aprendizagem |

### Resultado esperado (fim da sessão)

Cada mentorando sai com:

- Pelo menos um **perfil de Cliente Ideal** estruturado (versão completa ou versão 3 perguntas, consoante o plano)
- Clareza sobre **Ponto A → Ponto B** (dor → transformação desejada)
- Consciência de **onde usar** o avatar no dia a dia de vendas (prospeção, mensagens, objeções)
- Um **próximo passo concreto** na fase **P** (Prospeção) do PACE

### Duração sugerida

| Formato | Tempo | Módulo CloserPace |
|---------|-------|-------------------|
| Sessão introdutória | 45–60 min | Cliente Ideal 3 perguntas (`/cliente-ideal`) |
| Workshop completo | 90–120 min | Workshop Avatar Premium (`/avatar-workshop`) |

---

## 2. Porque analisar o Avatar / Cliente Ideal?

### Necessidades que o exercício responde

1. **Falta de foco** — falar com “todo o mundo” e não converter ninguém
2. **Mensagens genéricas** — emails, posts e pitches que não ressoam
3. **Objeções surpresa** — não antecipar receios antes da reunião
4. **Canais errados** — estar no LinkedIn quando o cliente está noutro sítio
5. **Decisão emocional vs. racional** — não saber o que realmente move a compra
6. **Dificuldade em qualificar** — perder tempo com quem nunca vai comprar

### Vantagens de ter o avatar bem definido

| Vantagem | Impacto prático |
|----------|-----------------|
| **Foco comercial** | Menos leads frios, mais conversas qualificadas |
| **Comunicação personalizada** | Linguagem, tom e exemplos alinhados com a dor real |
| **Antecipação de objeções** | Respostas preparadas antes do contacto |
| **Escolha de canais** | Prospeção onde o cliente já está |
| **Pitch mais curto e relevante** | Menos “features”, mais transformação |
| **Métricas de prospeção** | Metas realistas (quantos contactos, que perfil, que canal) |
| **Empatia sistemática** | Decisões de produto, preço e oferta mais coerentes |
| **Reutilização** | O mesmo avatar alimenta mensagens, role-play, filtros LinkedIn |

### Onde isto se encaixa no PACE

```
P — Prospeção     ← AVATAR É A BASE (quem contactar, como, onde, com que mensagem)
A — Atendimento   ← Usa dores, linguagem e objeções do avatar
C — Conversão     ← Gatilhos de compra e barreiras já mapeados
E — Empoderamento ← Ponto B define o resultado que o cliente quer manter
```

**Mensagem-chave para o slide de abertura:**  
*«Sem cliente ideal definido, estás a vender no escuro. Com avatar, cada contacto tem intenção.»*

---

## 3. O ecossistema CloserPace (mapa rápido)

```
/cliente-ideal          → redirecciona para /cliente-ideal-gratis (3 perguntas, gratuito)
/avatar-info            → Biblioteca multi-avatar (Premium / PACEnext)
/avatar-workshop        → Workshop guiado passo a passo (Premium / PACEnext)
/client-avatar/:id      → Perfil completo compilado (foto, PDF, PACE, jornada)
/mensagens-prospeccao   → Mensagens Email/WhatsApp/LinkedIn a partir do avatar
/avatar-roleplay        → Simular pitch e objeções com IA
/avatar-comparison      → Comparar 2+ avatares (nichos diferentes)
```

### Biblioteca multi-avatar (`/avatar-info`)

Não é um hub «um perfil ou nada». Cada utilizador com acesso vê:

- **Grelha de avatares compilados** — um card por perfil (nome, foto, resumo, data)
- **Sessões em curso** — retomar workshop interrompido
- **Criar novo avatar** — sempre com `?new=1` (não sobrescreve os anteriores)
- **Melhorar** — reabre a sessão desse avatar específico
- **Comparar** — selecionar 2+ avatares e ir a `/avatar-comparison`
- **Apagar** — remove avatar + respostas + fotos (RPC `delete_avatar_bundle`)

**Mensagem para a sala:** *«Podes ter tantos clientes ideais quantas audiências ou nichos servires — a arquiteta de interiores pode ter um avatar para particulares, outro para escritórios, outro para restauração, e compará-los lado a lado.»*

### Qual módulo usar na sessão?

| Situação | URL | Notas |
|----------|-----|-------|
| Grupo misto / primeiro contacto com a ferramenta | `https://closerpace.com/cliente-ideal` | 3 perguntas, ~10 min, resultado por email |
| Mentorandos **Premium** ou **PACEnext** | `https://closerpace.com/avatar-workshop?new=1` | Workshop completo, ~20–40 min |
| Retomar sessão interrompida | `https://closerpace.com/avatar-info` | Card «Continuar» na sessão em curso |

### Acesso ao workshop — Premium e PACEnext

No código (`useAvatarAccess.ts`, `AvatarWorkshop.tsx`), o workshop completo está disponível quando `user_tier` é **`premium`** ou **`next`** (PACEnext), além de admin e contas de teste.

**Dizer explicitamente aos PACEnext:** *«Isto já está incluído no vosso plano — não é um extra. O acesso completo ao workshop, biblioteca, comparação e role-play é vosso.»*

> **Importante para o facilitador:** ao criar novo avatar, usar sempre `?new=1` para não reutilizar a última sessão por engano.

---

## 4. Roteiro slide a slide (PowerPoint + CloserPace)

Legenda em cada bloco:

- **[SLIDE]** — o que mostras / desenvolves tu
- **[TU]** — o que dizes ou demonstras ao vivo
- **[MENTORANDOS]** — o que preenchem no CloserPace neste momento
- **[SINCRONIZAÇÃO]** — pausa para partilha ou validação

---

### BLOCO 0 — Abertura (5–8 min)

**[SLIDE] Título:** «Quem é o teu Cliente Ideal?»  
**[SLIDE] Subtítulo:** Porque vender a todos é vender a ninguém

**[TU]**
- Contar uma história curta: vendedor que falava com o perfil errado (ou o teu caso)
- Apresentar o objectivo da sessão: *«Hoje não vamos só ouvir — vamos construir o avatar juntos, em directo»*
- Mostrar o URL que vão usar e pedir login antecipado (Premium / PACEnext)
- **PACEnext:** confirmar logo que o workshop completo já está incluído no plano deles

**[MENTORANDOS]**
- Entrar em closerpace.com
- Premium: ir a `/avatar-info` → «Criar novo avatar»
- Outros: ir a `/cliente-ideal`

**[SINCRONIZAÇÃO]**  
Confirmar que todos estão na página certa antes de avançar.

---

### BLOCO 1 — Contexto e demografia (10–12 min)

**[SLIDE] Conceito:** O avatar não é estatística — é uma pessoa concreta  
**[SLIDE] Perguntas-guia:**
- O que vendes e a quem?
- Idade, profissão, localização, rendimento, escolaridade?

**[TU]**
- Explicar diferença entre **mercado-alvo** (grupo) e **avatar** (persona nomeada)
- Dar o teu exemplo de negócio + demografia (2 min)
- Fase PACE: **Prospeção** — «Antes de contactar, preciso de saber quem procurar»

**[MENTORANDOS] — Workshop Premium / PACEnext**

| Etapa | Pergunta no módulo | Chave workshop* |
|-------|-------------------|-----------------|
| 1 | «Para começar, fala-me brevemente sobre o teu negócio ou produto…» | `contexto_negocio` |
| 2 | «Descreve as características demográficas do teu cliente ideal…» | `demografia_basica` |

\* *Chaves internas (`question_key` nas respostas do workshop). Perfil compilado: `avatar_name`, `avatar_photo_url` em `client_avatars`.*

**[MENTORANDOS] — Versão 3 perguntas**

| Etapa | Pergunta | Campo |
|-------|----------|-------|
| 1 | «Qual o problema mais urgente que o teu cliente ideal enfrenta?» | Dor principal (antecipa Ponto A) |

**[SINCRONIZAÇÃO]**  
Pedir a 2 mentorandos: *«Em uma frase, o que vendes e para quem?»*

---

### BLOCO 2 — Psicografia e identidade (10–15 min)

**[SLIDE] Conceito:** Valores, interesses, estilo de vida — o «porquê» por trás dos números  
**[SLIDE] Técnica:** Dar nome e rosto ao avatar (ancoragem emocional)

**[TU]**
- Explicar psicografia vs. demografia (tabela simples no slide)
- Mostrar como um **nome** muda a forma como pensamos no cliente (*«Não é um empresário — é a Ana, 42 anos, consultora…»*)
- Se Premium: mencionar geração de **foto por IA** como ferramenta de empatia, não decoração

**[MENTORANDOS] — Workshop Premium / PACEnext**

| Etapa | Pergunta | Chave workshop* |
|-------|----------|-----------------|
| 3 | Valores, interesses e estilo de vida | `valores_interesses` |
| 4 | Escolher nome para o avatar | `nome_avatar` → compilado como `avatar_name` |
| 5 | Estilo e características da foto | `estilo_foto` → compilado como `avatar_photo_url` |

**[MENTORANDOS] — Versão 3 perguntas**

| Etapa | Pergunta | Campo |
|-------|----------|-------|
| 2 | «Onde é que ele procura soluções?» | Canais |

**[SINCRONIZAÇÃO]**  
*«Alguém quer partilhar o nome que escolheu e porque?»*

---

### BLOCO 3 — Ponto A e Ponto B (12–15 min)

**[SLIDE] Diagrama:** Ponto A (situação actual / dor) → Ponte (a tua solução) → Ponto B (transformação)

**[TU]**
- Desenvolver ao vivo o teu Ponto A e Ponto B (este é um momento forte de **demonstração tua**)
- Ligar à metodologia: cliente compra **saída da dor**, não produto
- Introduzir framework **CLARA** (para aprofundamento quando a resposta é superficial):
  - **C**ontexto — dia típico, papel, ambiente
  - **L**imitações — frustrações, medos, tentativas falhadas
  - **A**mbições — objectivo, sucesso, referências
  - **R**ecursos — investimento, tempo, apoio
  - **A**ção — o que o leva a decidir comprar
- **Demonstrar ao vivo:** quando a qualidade da resposta fica abaixo de 60%, aparecem **sugestões CLARA inline** (caixa roxa «Perguntas CLARA para Qualificar») — funcionalidade confirmada e activa no workshop

**[MENTORANDOS] — Workshop Premium / PACEnext**

| Etapa | Pergunta | Chave workshop* |
|-------|----------|-----------------|
| 6 | Principais dores e frustrações | `dores_principais` (Ponto A) |
| 7 | Objectivos e aspirações | `objetivos_aspiracoes` (Ponto B) |

**[MENTORANDOS] — Versão 3 perguntas**

| Etapa | Pergunta | Campo |
|-------|----------|-------|
| 3 | «O que o impede de resolver sozinho?» | Barreiras / objeções |

**[SINCRONIZAÇÃO]**  
Exercício rápido em voz: *«Qual é a dor número 1 do teu avatar?»* (30 seg cada, 2–3 voluntários)

---

### BLOCO 4 — Comportamento de compra (10–12 min)

**[SLIDE] Os 3 pilares:** Objeções · Canais · Gatilhos de decisão

**[TU]**
- Objeções: listar as 3 mais comuns do teu sector
- Canais: onde o avatar **consome informação** vs. onde **decide comprar**
- Gatilhos: emocionais (medo, ambição, pertença) vs. racionais (ROI, tempo, prova social)
- Reforçar **CLARA em acção:** se a resposta for vaga, a IA mostra perguntas CLARA mapeadas à etapa actual (ex.: dores → limitações; objeções → tentativas falhadas). Os mentorandos podem integrar essas pistas na resposta antes de avançar

**[MENTORANDOS] — Workshop Premium / PACEnext**

| Etapa | Pergunta | Chave workshop* |
|-------|----------|-----------------|
| 8 | Objeções e receios antes de comprar | `objecoes_receios` |
| 9 | Canais de comunicação preferidos | `canais_preferidos` |
| 10 | Gatilhos emocionais e racionais de compra | `gatilhos_compra` |

**[SINCRONIZAÇÃO]**  
Pergunta ao grupo: *«Qual objeção vos aparece mais vezes?»* — anotar no quadro/slide

---

### BLOCO 5 — Compilação e perfil final (8–10 min)

**[SLIDE] O que o CloserPace gera automaticamente**

**[TU]**
- Explicar o processo de **compilação** (IA cruza todas as respostas)
- Percorrer (demo) um perfil completo em `/client-avatar/:id`:
  - Foto e nome
  - História narrativa («Um dia na vida de…»)
  - Mapa de empatia
  - Jornada do cliente
  - Recomendações PACE personalizadas
  - Exportação PDF
  - Filtros Sales Navigator (LinkedIn)

**[MENTORANDOS]**
- Clicar **Compilar / Finalizar** no workshop
- Aguardar geração (2–5 min)
- Explorar o perfil gerado
- Versão 3 perguntas: ver perfil IA + receber por email

**[SINCRONIZAÇÃO]**  
Enquanto compila: tu fazes recap dos 4 blocos anteriores no slide resumo.

---

### BLOCO 6 — Da teoria à acção (10–15 min)

**[SLIDE] «E agora? Aplicar na Prospeção (P)»**

**[TU]**
- Mostrar encadeamento no CloserPace:
  1. Avatar → **Mensagens de Prospeção** (`/mensagens-prospeccao`)
  2. Avatar → **Role-play** (`/avatar-roleplay`) — praticar pitch e objeções
  3. Vários avatares → **Comparação** (`/avatar-comparison`) — nichos distintos
- **Multi-audiência:** voltar a `/avatar-info` → «Criar novo avatar» (`?new=1`) — cada perfil fica na biblioteca; os anteriores não se perdem. Exemplo: arquiteta de interiores com avatares para particulares, escritórios e restauração; usar «Comparar selecionados» para ver diferenças de dores e canais
- Desafio final: *«Nas próximas 48h, envia 3 mensagens usando o perfil que criaste hoje»*

**[MENTORANDOS]**
- Escolher **uma** acção imediata:
  - [ ] Gerar 1 mensagem de prospeção
  - [ ] Fazer 1 role-play de 5 min
  - [ ] Exportar PDF e guardar no telemóvel
  - [ ] Copiar filtros Sales Navigator

**[SINCRONIZAÇÃO]**  
Cada um diz em 1 frase qual acção vai executar esta semana.

---

### BLOCO 7 — Fecho (3–5 min)

**[SLIDE] Resumo + próximo passo PACE**

**[TU]**
- 3 takeaways (sugestão):
  1. Avatar = pessoa concreta, não segmento vago
  2. Ponto A → Ponto B guia toda a comunicação
  3. CloserPace transforma respostas em ferramentas de acção
- Indicar `/avatar-faq` para dúvidas posteriores
- Convite: melhorar o avatar ao longo das próximas semanas (botão «Melhorar» na biblioteca)

---

## 5. Conteúdo sugerido para slides PowerPoint

| # | Título do slide | Tipo | Notas |
|---|-----------------|------|-------|
| 1 | Quem é o teu Cliente Ideal? | Título | Logo CloserPace + PACE |
| 2 | Vender a todos = vender a ninguém | Problema | Estatística ou história |
| 3 | O que é um Avatar vs. Mercado-alvo | Conceito | Tabela comparativa |
| 4 | Porque precisas disto agora | Necessidades | 6 bullets (secção 2) |
| 5 | O que ganhas com o avatar definido | Benefícios | 8 bullets (secção 2) |
| 6 | Avatar na metodologia PACE | Framework | Diagrama P-A-C-E |
| 7 | Demografia — quem é? | Ensino | Exemplo teu |
| 8 | Psicografia — o que valoriza? | Ensino | Exemplo teu |
| 9 | Ponto A → Ponto B | Diagrama | **Desenvolvimento teu ao vivo** |
| 10 | Objeções, Canais, Gatilhos | Ensino | 3 colunas |
| 11 | Framework CLARA (opcional) | Aprofundamento | 5 letras |
| 12 | O que o CloserPace gera | Demo | Screenshots ou live |
| 13 | Da teoria à acção | Aplicação | Fluxo avatar → mensagens → role-play |
| 14 | O teu compromisso esta semana | Fecho | Espaço para anotar acção |

---

## 6. Ficha de apoio ao facilitador (checklist)

### Antes da sessão

- [ ] Confirmar plano dos mentorandos (gratuito vs. Premium / **PACEnext**)
- [ ] **PACEnext:** lembrar no início que o workshop completo já está incluído
- [ ] Testar login em closerpace.com
- [ ] Preparar **exemplo teu** de avatar (para demonstração no Bloco 3)
- [ ] Enviar link antecipado: `/avatar-workshop?new=1` ou `/cliente-ideal`
- [ ] Ter PDF de exemplo exportado (backup se a IA demorar)

### Durante a sessão

- [ ] Não avançar slide até confirmar que a maioria preencheu a etapa
- [ ] Usar temporizador visível (3–5 min por pergunta)
- [ ] Se a IA pedir «melhorar resposta» ou mostrar caixa roxa CLARA: explicar que é qualificação automática (qualidade abaixo de 60%) — **funciona de forma fiável**
- [ ] Se alguém ficar atrás: pode continuar depois (sessão guarda progresso)

### Depois da sessão

- [ ] Enviar resumo com links: avatar-info, mensagens-prospeccao, avatar-roleplay
- [ ] Sugerir revisão do avatar em 30 dias (mercado muda)
- [ ] Ligar à próxima sessão PACE (ex.: Prospeção / Mensagens)

---

## 7. Prompt base para Claude Cowork/Design ou ChatGPT

Copia e adapta este bloco para gerar os slides visuais:

```
Cria uma apresentação profissional (12–14 slides) sobre "Avatar / Cliente Ideal"
para uma sessão de mentoria de vendas B2B/B2C, metodologia PACE.

Contexto:
- O facilitador apresenta conceitos em PowerPoint
- Os mentorandos preenchem simultaneamente o módulo CloserPace (closerpace.com)
- Tom: direto, prático, português de Portugal
- Público: microempreendedores e vendedores

Estrutura obrigatória dos slides:
1. Título impactante
2. Problema (vender a todos)
3. Avatar vs mercado-alvo (tabela)
4. 6 necessidades que o avatar resolve
5. 8 vantagens práticas
6. Posição do avatar na fase P (Prospeção) do PACE
7. Demografia (com exemplo)
8. Psicografia (com exemplo)
9. Diagrama Ponto A → Ponto B (slide para o facilitador desenvolver ao vivo)
10. Objeções + Canais + Gatilhos (3 colunas)
11. Framework CLARA (C-L-A-R-A)
12. Outputs do CloserPace (foto, narrativa, mapa empatia, PDF, PACE)
13. Aplicação: mensagens, role-play, Sales Navigator
14. Fecho com compromisso de acção

Estilo visual:
- Limpo, moderno, cores sóbrias (azul/verde profissional)
- Ícones simples, pouco texto por slide
- Slide 9 com espaço grande para o facilitador escrever ao vivo
- Incluir notas do apresentador em cada slide com timing sugerido

Incluir também um roteiro minute-a-minute para sessão de 90 minutos.
```

---

## 8. Tabela de sincronização rápida (cola no telemóvel)

| Min | Slide | Tu dizes / fazes | Mentorandos no CloserPace |
|-----|-------|------------------|---------------------------|
| 0–5 | 1–2 | Abertura + problema | Login + entrar no módulo |
| 5–17 | 3–7 | Avatar, demografia, exemplo | Contexto + demografia (ou P1) |
| 17–30 | 8–9 | Psicografia, nome, Ponto A/B | Valores + nome + foto (ou P2) |
| 30–42 | 10–11 | Objeções, canais, gatilhos | Dores + objectivos (ou P3) |
| 42–52 | 10 | Comportamento de compra | Objeções + canais + gatilhos |
| 52–60 | 12 | Demo perfil compilado | Compilar + explorar resultado |
| 60–75 | 13 | Mensagens, role-play | Escolher 1 acção prática |
| 75–80 | 14 | Fecho + compromisso | Anotar próximo passo |

---

## 9. Mensagens-chave para memorizar

1. **«Cliente ideal não é quem podes vender — é quem precisas de encontrar.»**
2. **«Se não consegues dar nome e rosto, ainda não conheces o teu mercado.»**
3. **«Ponto A é a dor; Ponto B é a vida depois de ti. Tu és a ponte.»**
4. **«Objeção mapeada no avatar deixa de ser surpresa na reunião.»**
5. **«O CloserPace não substitui o teu raciocínio — acelera-o e guarda-o.»**

---

## 10. Referências técnicas (CloserPace)

| Recurso | URL interna |
|---------|-------------|
| Workshop (novo) | `/avatar-workshop?new=1` |
| Biblioteca multi-avatar | `/avatar-info` |
| Perfil compilado | `/client-avatar/:id` |
| Cliente Ideal 3 perguntas | `/cliente-ideal` → `/cliente-ideal-gratis` |
| Mensagens prospeção | `/mensagens-prospeccao` |
| Role-play | `/avatar-roleplay` |
| Comparação | `/avatar-comparison` |
| FAQ | `/avatar-faq` |

**Tier de acesso:** Workshop completo = `user_tier` **`premium`** ou **`next`** (PACEnext), mais admin e contas de teste. Versão 3 perguntas = gratuita (lead magnet).

### Nota para Cursor / manutenção técnica

| Contexto | Nome no código / BD |
|----------|---------------------|
| Perguntas do workshop | `question_key` (ex.: `nome_avatar`, `dores_principais`) — constante `AVATAR_QUESTIONS` em `AvatarWorkshop.tsx` |
| Perfil compilado | `avatar_name`, `avatar_photo_url`, `compiled_data`, `narrative_story` — tabela `client_avatars` |
| Sugestões CLARA | `claraMapping.ts` — mapa `avatarQuestionKey` → perguntas CLARA; UI quando `analysis.qualidade < 60` |

---

## 11. Verificação no código (30/06/2026)

| Afirmação do documento | Confirmado em |
|------------------------|---------------|
| Biblioteca multi-avatar em `/avatar-info` | `AvatarInfo.tsx`, `useAvatarLibrary.ts`, `AvatarCard.tsx` |
| Criar vários avatares sem perder anteriores | `?new=1` em `AvatarWorkshop.tsx`; grelha + compare em `AvatarInfo.tsx` |
| PACEnext = acesso Premium ao workshop | `useAvatarAccess.ts` L47: `user_tier === "premium" \|\| user_tier === "next"` |
| CLARA inline quando resposta superficial | `AvatarWorkshop.tsx` L2106–2129 + `claraMapping.ts` |
| 10 perguntas do workshop | `AVATAR_QUESTIONS` em `AvatarWorkshop.tsx` |
| Redirect `/cliente-ideal` | `App.tsx` L487 → `/cliente-ideal-gratis` |

---

*Documento preparado para apresentação híbrida. Ajustar timings consoante o número de participantes e o plano CloserPace de cada um.*
