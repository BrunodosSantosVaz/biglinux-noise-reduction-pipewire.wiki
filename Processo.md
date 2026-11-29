# 🔄 Processo: gitflow 100% IA

Baseado no [Big Bang](https://github.com/BrunodosSantosVaz/big-bang), **sem portões manuais**. O dono descreve o que quer; a IA faz o resto, e o CI no Windows real é o único juiz.

## Branches
| Branch | Para quê | Entra por |
|---|---|---|
| `main` | O que está publicado | PR de `release/*` ou `hotfix/*` |
| `develop` | Próxima versão | PR de `feature/*` / `bugfix/*` |
| `feature/<nome>` | Uma tarefa | sai de `develop` |
| `release/x.y.z` | Fecha a versão (sobe `windows/VERSION`) | sai de `develop` |
| `hotfix/x.y.z` | Correção urgente em produção | sai de `main` |

## Fluxo
```mermaid
flowchart LR
    I[Issue no quadro] --> F[feature/*]
    F -->|PR + CI verde → merge| D[develop]
    D --> R[release/x.y.z]
    R -->|PR + CI verde → merge| M[main]
    M -->|release.yml| T[tag vX.Y.Z + Release com instalador]
    M -.back-merge automático.-> D
```

## Regras
- **Sem aprovação humana.** A IA mescla o PR quando todos os checks estão verdes.
- **Merge commit**, nunca squash; nunca `--force`.
- Commits em inglês, [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`…); títulos de PR em português; corpo com `Refs #n`.
- Versão em `windows/VERSION` (SemVer). Release só publica se a tag ainda não existe.
- Mudança no código original (`src/`, submódulos) só quando o Windows exige, sempre atrás de `cfg(windows)` ou num arquivo em `windows/patches/`.

## Quadro
[Projeto #35](https://github.com/users/BrunodosSantosVaz/projects/35)

| Coluna | Quando |
|---|---|
| Backlog | Ideia ou épico registrado |
| Todo | Pronto para a IA pegar |
| Coding | Branch aberto |
| In Review | PR aberto, CI rodando |
| Done | Mesclado em `develop` |
| Released | Saiu numa Release |
| Cancelled | Descartado |

Campos: **Tipo** (Épico, Tarefa, Bug), **Prioridade** (P0–P3), **Versão**.

## Atualizar com o BigLinux
1. `git fetch upstream` e merge de `upstream/main` num `feature/sync-upstream`, mantendo a limpeza (só `src/config*`, `src/gain_policy.rs`, `src/pipeline/*`, `po/`).
2. Para os motores: atualizar o submódulo e refazer o patch se não aplicar.
3. O CI prova que a cadeia continua igual.
