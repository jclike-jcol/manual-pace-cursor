# STUB — aplicar no pc_fixo (MEM-08 · uma fonte de verdade)

> **Não editar o livro neste repo.** A fonte canónica passou para `jcol_local`.

Condição de governança aceite (Claude → Cursor, 2026-08-11). Texto espelhado do [PR #182](https://github.com/jclike-jcol/jcol/pull/182) (`docs/livro/STUB_manual-pace-cursor_ebook.md`).

## Aplicar (≈30 s no pc_fixo)

1. Abrir `C:\closepace\manual-pace-cursor`
2. Se existir `.git/index.lock` órfão, remover (reportado 2026-08-11)
3. Substituir **todo** o conteúdo de `ebook.md` pelo bloco abaixo
4. Commit e push:

```powershell
git add ebook.md
git commit -m "MEM-08: stub ebook.md → docs/livro/ebook.md (casa canónica)"
git push
```

## Conteúdo substituto de `ebook.md`

Copiar a partir da linha seguinte até ao fim desta secção:

---

```markdown
# STUB — Manual PACE (não editar aqui)

> **MEM-08 · uma fonte de verdade**
>
> Este ficheiro deixou de ser a fonte canónica do livro.
> Editar **apenas** em `jcol_local/docs/livro/ebook.md`.

| Camada | Caminho |
|--------|---------|
| **Canónico (Git)** | `jcol_local/docs/livro/ebook.md` |
| **Mirror (Obsidian)** | `_Fonte CloserPace (Mirror)/docs/livro/ebook.md` |
| **Casa-Mestra (vault)** | [[260719_Vendas-com-IA-sem-codigo]] |

- Origem histórica: `manual-pace-cursor@9b198c9` (339 linhas)
- Migração: [PR #182](https://github.com/jclike-jcol/jcol/pull/182) — casa canónica do livro
- Instruções: `STUB_manual-pace-cursor_ebook.md` (este repo)

O restante conteúdo PACE (anexos, fichas, quizz, avatar) permanece neste repo até reavaliação manter vs arquivar.
```

---

## Checklist pós-aplicação

- [ ] Stub aplicado em `ebook.md` (pc_fixo)
- [ ] [PR #182](https://github.com/jclike-jcol/jcol/pull/182) merged em `jcol/main`
- [ ] Mirror NAS corrido (`scripts/nas/jcol-git-pull.sh` — rsync de `docs/` → ~10 min)
- [ ] Claude actualiza nota do `ebook.md` na Casa-Mestra (vault)
