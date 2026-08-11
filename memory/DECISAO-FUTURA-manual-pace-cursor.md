# DECISÃO — `manual-pace-cursor` · **ARQUIVAR**

> **Sessão:** AGP#1  
> **Decisão:** **ARQUIVAR** (JC, 2026-08-11)  
> **Registo:** [PR #3](https://github.com/jclike-jcol/manual-pace-cursor/pull/3) merged  
> **Contexto:** livro migrado para `jcol/docs/livro/ebook.md`; stub MEM-08 aplicado; sessão AGP#1 fechada.

---

## Decisão fechada

| Campo | Valor |
|-------|-------|
| **Veredicto** | **Arquivar** repo `manual-pace-cursor` |
| **Quem decidiu** | JC |
| **Quando** | 2026-08-11 |
| **Motivo** | Repo esvaziado do essencial (livro); conteúdo canónico em `jcol`; dispersão a eliminar |

---

## Situação actual

| Aspecto | Estado |
|---------|--------|
| Livro (`ebook.md`) | Stub → canónico em `jcol/docs/livro/ebook.md` |
| Repo GitHub | `jclike-jcol/manual-pace-cursor` — **a arquivar** |
| Local pc_fixo | `C:\closepace\manual-pace-cursor` — **a mover para `_Arquivo\`** |
| Ficha técnica (jcol) | `docs/codigo-docs/manual-pace-cursor.md` |
| Canónico CloserPace | `jclike-jcol/jcol` (`C:\closepace\jcol_local`) |

---

## Inventário do que resta (referência histórica)

Materiais PACE **não migrados** — preservados no histórico Git até arquivamento:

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
| `memory/` | Registos AGP#1 (handoffs, decisões) |
| `STUB_manual-pace-cursor_ebook.md` | Documentação MEM-08 |

> Se algum destes ficheiros voltar a ser necessário em produção, migrar para `jcol/docs/pace/` **antes** de apagar o arquivo local.

---

## Checklist de arquivamento (execução física)

### GitHub

- [ ] Confirmar que `main` está actualizado (sem conflitos pendentes)
- [ ] Settings → **Archive this repository** em `jclike-jcol/manual-pace-cursor`
- [ ] Repo fica read-only; histórico preservado

### pc_fixo

- [ ] `git pull` (último estado)
- [ ] Mover pasta: `C:\closepace\manual-pace-cursor` → `C:\closepace\_Arquivo\manual-pace-cursor`
- [ ] Remover `.git/index.lock` se existir (lock órfão reportado AGP#1)
- [ ] Actualizar `Closepace.code-workspace` — remover entrada deste repo
- [ ] Actualizar `CLOSEPACE_LEIA_ISTO.md` se referenciar este repo como activo

### Governança (opcional)

- [ ] Registar em `jcol/docs/DECISIONS_LOG.md` (repo canónico)
- [ ] Claude/Cowork: nota no vault JC-Brain (repo arquivado, canónico em `jcol`)

---

## Notas de governança (histórico Slack AGP#1)

- Claude (2026-08-11): *«com o livro a sair de manual-pace-cursor, esse repo fica esvaziado do essencial — a seguir reavaliamos se ainda justifica ficar ou passa a arquivar.»*
- JC (2026-08-11): estratégia pragmática — fontes de verdade separadas (`jcol` + JC-Brain).
- JC (2026-08-11, tarde): **decisão fechada — arquivar.**

---

## Ligações

- Handoff AGP#1: [HANDOFF-AGP1-CASA-CANONICA-LIVRO.md](HANDOFF-AGP1-CASA-CANONICA-LIVRO.md)
- Sessão: [2026-08-11.md](2026-08-11.md)
- Repo canónico: `jclike-jcol/jcol` · `C:\closepace\jcol_local`

---

*Decisão ARQUIVAR — JC, 2026-08-11. Execução física pendente pc_fixo + GitHub Archive.*
