# DECISÃO FUTURA — `manual-pace-cursor` · manter vs arquivar

> **Sessão:** AGP#1  
> **Registado:** 2026-08-11  
> **Estado:** **adiado** — decisão quando as necessidades o justificarem  
> **Contexto:** após migração do livro para casa canónica em `jcol/docs/livro/ebook.md` e stub MEM-08 aplicado neste repo.

---

## Situação actual (pós-AGP#1)

| Aspecto | Estado |
|---------|--------|
| Livro (`ebook.md`) | **Stub** — canónico em `jcol/docs/livro/ebook.md` |
| Repo | **Vivo** — mantém conteúdo PACE complementar |
| GitHub | `jclike-jcol/manual-pace-cursor` |
| Local pc_fixo | `C:\closepace\manual-pace-cursor` |
| Ficha técnica (jcol) | `docs/codigo-docs/manual-pace-cursor.md` |

---

## O que ainda vive neste repo

Conteúdo **não migrado** para `jcol` (anexos e materiais PACE):

| Ficheiro / pasta | Propósito |
|------------------|-----------|
| `apresentacao-avatar-cliente-ideal.md` | Roteiro apresentação avatar/cliente ideal |
| `fichas-trabalho-pace.md` | Fichas de trabalho PACE |
| `quizz-qualificacao-ia.md` | Quizz de qualificação |
| `checklist-pace.md` | Checklist operacional |
| `lista-verificacao-pace.md` | Lista de verificação |
| `scripts-pace.md` | Scripts / roteiros |
| `leituras-links-pace.md` | Leituras e links |
| `INCONGRUENCIAS-INDICE-TEXTO.md` | Incongruências índice vs texto |
| `fonte.txt` | Notas fonte |
| `cursorrules.txt` | Regras Cursor (mentor PACE) |
| `memory/` | Registos de sessão e handoffs |
| `STUB_manual-pace-cursor_ebook.md` | Documentação MEM-08 |

---

## Opções de decisão (para avaliar no futuro)

| Opção | Quando faz sentido | Risco |
|-------|-------------------|-------|
| **Manter** | Conteúdo PACE ainda editado/consultado aqui; equipa não precisa de tudo em `jcol` | Dispersão residual (mitigada pelo stub) |
| **Migrar restantes → `jcol/docs/`** | Quiser uma única casa Git para todo o PACE | Esforço de migração + stubs adicionais |
| **Arquivar repo** | Todo o conteúdo útil estiver em `jcol` ou vault; zero edição activa | Perder visibilidade se algo ficou só aqui |
| **Arquivar pasta local, manter GitHub** | pc_fixo limpo; histórico remoto preservado | Confusão se alguém clonar sem contexto |

---

## Critérios sugeridos para reavaliar

Decidir **manter vs arquivar vs migrar** quando:

1. **Ninguém edita** ficheiros PACE neste repo durante **≥ 3 meses** (ou marco de produto definido pelo JC).
2. **Conteúdo restante** tiver casa canónica definida em `jcol` ou JC-Brain (como o livro).
3. **Reorganização CloserPace** (ex. PR #177, #182, #197 em `jcol`) estabilizar estrutura `docs/`.
4. **Governança Cowork** (Claude/vault) fechar mapa «uma fonte de verdade» para materiais PACE além do livro.

---

## Notas de governança (Slack AGP#1)

- Claude (2026-08-11): *«com o livro a sair de manual-pace-cursor, esse repo fica esvaziado do essencial — a seguir reavaliamos se ainda justifica ficar ou passa a arquivar.»*
- JC (2026-08-11): estratégia **C pragmática** — não monorepo físico; fontes de verdade separadas (`jcol` = código/docs técnicos; JC-Brain = governação).
- **Não decidir à pressa:** arquivar só após inventário do que resta (tabela acima) e confirmação de que não há links activos no vault ou no código a apontar para paths deste repo (excepto stub/histórico).

---

## Acção quando chegar a hora

1. Inventário actualizado (diff vs esta lista).
2. Decisão JC + registo em `memory/` ou `jcol/docs/DECISIONS_LOG.md`.
3. Se arquivar: GitHub → Archive; pc_fixo → mover para `_Arquivo/` ou equivalente; actualizar `Closepace.code-workspace`.
4. Se migrar: copiar para `jcol/docs/pace/` (ou pasta acordada), stubs aqui, mirror NAS cobre o resto.

---

## Ligações

- Handoff AGP#1: [HANDOFF-AGP1-CASA-CANONICA-LIVRO.md](HANDOFF-AGP1-CASA-CANONICA-LIVRO.md)
- Sessão: [2026-08-11.md](2026-08-11.md)
- Repo canónico CloserPace: `jclike-jcol/jcol` (`C:\closepace\jcol_local`)

---

*Decisão adiada por acordo JC — 2026-08-11.*
