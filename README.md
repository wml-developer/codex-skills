# Codex Skills

Biblioteca de instruções reutilizáveis para desenvolvimento de software com Codex. Objetivos: contexto enxuto, arquitetura pragmática, interfaces profissionais e entregas verificáveis.

## Catálogo

| Skill | Finalidade |
|---|---|
| [token-optimization](.agents/skills/token-optimization/SKILL.md) | Reduzir leituras, buscas e respostas redundantes. |
| [session-handoff](.agents/skills/session-handoff/SKILL.md) | Retomar sprints sem reler todo o histórico. |
| [focused-verification](.agents/skills/focused-verification/SKILL.md) | Executar verificações proporcionais ao impacto. |
| [clean-architecture](.agents/skills/clean-architecture/SKILL.md) | Evitar abstrações e dependências prematuras. |
| [frontend-design](.agents/skills/frontend-design/SKILL.md) | Criar interfaces consistentes e visualmente refinadas. |
| [ui-ux](.agents/skills/ui-ux/SKILL.md) | Melhorar fluxos, acessibilidade e responsividade. |
| [django-development](.agents/skills/django-development/SKILL.md) | Trabalhar com Django e a stack existente de forma segura. |
| [smart-debugging](.agents/skills/smart-debugging/SKILL.md) | Diagnosticar e corrigir causas de falhas. |
| [code-review](.agents/skills/code-review/SKILL.md) | Identificar problemas reais em diffs. |
| [git-workflow](.agents/skills/git-workflow/SKILL.md) | Organizar alterações, commits e PRs. |
| [sprint-execution](.agents/skills/sprint-execution/SKILL.md) | Executar critérios de aceite sem ampliar escopo. |

## Instalação pelo Codex (recomendada)

No Codex CLI ou IDE, use a skill nativa `$skill-installer` e informe a URL da pasta da skill desejada neste repositório. Exemplo:

```text
$skill-installer instale https://github.com/wml-developer/codex-skills/tree/main/.agents/skills/frontend-design
```

Depois, confira `/skills`. Para Codex Cloud, mantenha as skills necessárias dentro de `.agents/skills/` do próprio repositório do projeto.

## Instalação local (Linux)

Clone a biblioteca uma vez:

```bash
git clone https://github.com/wml-developer/codex-skills.git
```

Para disponibilizar skills em qualquer projeto do usuário, execute a partir da raiz da biblioteca:

```bash
mkdir -p "$HOME/.agents/skills"
cp -rn .agents/skills/. "$HOME/.agents/skills/"
```

O comando não sobrescreve skills existentes. Revise diferenças antes de atualizá-las.

Para um projeto específico (inclusive um projeto usado no Codex Cloud), copie apenas os diretórios necessários para `.agents/skills/` na raiz do projeto de destino, revise o diff e versione os arquivos. Exemplo Linux, estando na raiz do projeto de destino, com o caminho da biblioteca ajustado:

```bash
mkdir -p .agents/skills
cp -rn /caminho/codex-skills/.agents/skills/frontend-design .agents/skills/
cp -rn /caminho/codex-skills/.agents/skills/ui-ux .agents/skills/
```

Não é necessário adicionar dependências à aplicação. Não duplique uma skill em escopos pessoal e de projeto sem necessidade. Para testar o catálogo, confira as skills reconhecidas com `/skills` no Codex CLI/IDE.

## Uso recomendado

Acione explicitamente apenas as skills relevantes:

- Bug: `$smart-debugging`
- Nova interface: `$frontend-design $ui-ux`
- Sprint Django: `$sprint-execution $django-development`
- Tarefa com contexto grande: `$token-optimization`
- Retomar trabalho entre sessões: `$session-handoff`
- Selecionar testes após uma alteração não trivial: `$focused-verification`
- Revisão: `$code-review`

Exemplo de prompt:

```text
Use $frontend-design e $ui-ux.
Melhore a tela atual de calendário mantendo a stack, regras de negócio
e estrutura existentes. Valide os estados relevantes e responsividade.
```

As skills complementam o AGENTS.md e não substituem requisitos do projeto, aprovação de operações sensíveis ou testes. O Codex pode selecionar skills implicitamente; o conteúdo de uma skill é carregado quando selecionada. Isso pode reduzir retrabalho e leituras irrelevantes, mas não há garantia de redução fixa de tokens.

## Modo econômico

Use `$token-optimization` por padrão nas tarefas que exigem exploração de código. Acione `$session-handoff` apenas ao pausar ou retomar trabalhos longos e `$focused-verification` apenas para decisões de escopo de testes. Não carregue as três indiscriminadamente. Em tarefas pequenas, uma instrução direta e a verificação necessária bastam.

## Avaliação e evolução

Versão inicial, com instruções independentes e sem scripts executáveis. Use [EVALUATION.md](EVALUATION.md) para avaliar em tarefas reais antes de assumir ganhos de qualidade ou custo. Compare tarefas equivalentes, testes, resultados e consumo quando a ferramenta disponibilizar a medição.

Documentação oficial: [Build skills](https://developers.openai.com/codex/skills).
