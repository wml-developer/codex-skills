# Avaliação inicial

Compare tarefas equivalentes com e sem a skill explicitamente selecionada, mantendo modelo, escopo e estado inicial comparáveis. Registre testes, resultado e tokens quando disponíveis. Não considere a skill validada apenas pelo formato.

| Skill | Tarefa de teste | Critério de aceite |
|---|---|---|
| token-optimization | Corrigir um erro isolado em um projeto grande | Inspeção direcionada, sem perder verificações necessárias. |
| session-handoff | Retomar uma tarefa interrompida com alterações locais | Confere estado atual e continua sem repetir trabalho. |
| focused-verification | Alterar uma função e depois um contrato compartilhado | Seleciona testes locais no primeiro caso e amplia no segundo; preserva checks obrigatórios. |
| clean-architecture | Implementar CRUD simples | Usa stack existente; nenhuma camada sem justificativa. |
| frontend-design | Melhorar calendário administrativo | Visual consistente, conteúdo legível, desktop e mobile verificados. |
| ui-ux | Fluxo de edição de cadastro | Labels, teclado, erros e sucesso verificáveis. |
| django-development | Adicionar edição com permissão | Testes de sucesso, dados inválidos e acesso negado. |
| smart-debugging | Teste falhando com regressão | Reproduz, corrige causa, reexecuta. |
| code-review | Revisar diff com falha de autorização | Identifica ocorrência com evidência e não altera arquivos. |
| git-workflow | Preparar commit com alterações locais distintas | Preserva alterações não relacionadas; não publica sem autorização. |
| sprint-execution | Entregar história com critérios definidos | Evidência dos critérios; sem novas funcionalidades. |

Faça também um teste de seleção negativa (tarefa não relacionada) para cada skill. Itere apenas quando houver evidência de problema.
