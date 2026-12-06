# Guia de contribuição

## Fluxo de trabalho

1. Abra uma issue com o problema, objetivo e critérios de aceite.
2. Atualize a branch principal: `git switch main` e `git pull --ff-only`.
3. Crie uma branch curta: `git switch -c feat/nome-da-tarefa`.
4. Faça alterações pequenas e focadas; revise o diff e execute as verificações locais disponíveis.
5. Envie a branch e abra um pull request para main, vinculando a issue.
6. Solicite revisão quando houver colaboradores; resolva comentários e aguarde as verificações de CI disponíveis antes do merge.

## Branches e commits

Use prefixos feat/, fix/, docs/, refactor/, test/ ou chore/ nas branches.
Adote Conventional Commits: `tipo(escopo opcional): descrição`.

| Tipo | Finalidade |
| --- | --- |
| feat | Funcionalidade |
| fix | Correção |
| docs | Documentação |
| refactor | Refatoração |
| test | Testes |
| chore | Manutenção |
| ci | Integração contínua |
| build | Build e dependências |
| style | Formatação sem mudança de comportamento |

Exemplo: `feat(auth): adicionar validação de login`.

## Critérios de conclusão

- Critérios de aceite atendidos.
- Código revisado e verificações disponíveis aprovadas.
- Documentação atualizada quando necessário.
- Nenhuma credencial, dado pessoal ou arquivo de ambiente real incluído.
- Pull request descreve alterações, validações e limitações.

Não publique dados reais em issues, logs ou capturas de tela. Reporte possíveis vulnerabilidades de forma privada ao mantenedor.
