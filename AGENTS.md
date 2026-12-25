# git-mcp

Trabalho de interface no console (`internal/console`) segue
[docs/design-system.md](docs/design-system.md). Tokens ficam no bloco `:root` de
`internal/console/console.css`; uma tela nova é comparada lado a lado com a
referência registrada lá.

## Regras de negócio

- **Procure a regra existente primeiro:** antes de criar função, validação ou cálculo que implemente uma regra de negócio, carregue a skill `lean-implementation` (`lucaswilliameufrasio/agent-skills`). Em edições rotineiras (texto, renomeação, teste isolado), não carregue.
