# Issue tracker: GitHub

Issues, specs e tickets deste repo são GitHub Issues em `johnlaff/incident-sense`. Use a API REST por `gh api`: nas sessões na nuvem o proxy recusa GraphQL, e com ele `gh issue`, `gh pr` e `gh project`. Dentro do clone, `gh` preenche `{owner}/{repo}` sozinho.

## Convenções

- **Criar**: `gh api repos/{owner}/{repo}/issues -f title='...' -F body=@corpo.md -f 'labels[]=ready-for-agent'`, com o corpo num arquivo.
- **Ler**: `gh api repos/{owner}/{repo}/issues/<n>` e `gh api repos/{owner}/{repo}/issues/<n>/comments`.
- **Listar**: `gh api -X GET repos/{owner}/{repo}/issues -f state=open -f labels=<label> -F per_page=100 --jq '.[] | select(.pull_request == null) | "#\(.number) \(.title)"'`. A API devolve PRs junto com as issues; o `select` os tira.
- **Comentar**: `gh api repos/{owner}/{repo}/issues/<n>/comments -F body=@comentario.md`
- **Labels**: `gh api repos/{owner}/{repo}/issues/<n>/labels -f 'labels[]=<label>'` aplica; `gh api -X DELETE repos/{owner}/{repo}/issues/<n>/labels/<label>` remove.
- **Fechar**: comente o motivo e depois `gh api -X PATCH repos/{owner}/{repo}/issues/<n> -f state=closed -f state_reason=completed` (ou `not_planned`).
- **Sub-issue**: `gh api repos/{owner}/{repo}/issues/<mãe>/sub_issues -F sub_issue_id=<id>`.
- **Bloqueio**: `gh api repos/{owner}/{repo}/issues/<filha>/dependencies/blocked_by -F issue_id=<id>`. É a dependência nativa do GitHub, visível na página da issue.
- **Bloqueadores abertos**: `gh api repos/{owner}/{repo}/issues/<n> --jq .issue_dependencies_summary.blocked_by`. Zero quer dizer que o ticket pode começar.

O `<id>` da sub-issue e do bloqueio é o database id (`gh api repos/{owner}/{repo}/issues/<n> --jq .id`), não o número.

## Spec e tickets

Uma spec é uma issue (`Spec: …`). Os tickets dela são sub-issues (`Sessão: …`) com a label `ready-for-agent`, e o "blocked by" nativo quando um depende do outro; a spec #80, já fechada, é o modelo. Trabalhe a fronteira: os tickets abertos, sem responsável e sem bloqueador aberto.

```bash
gh api 'repos/{owner}/{repo}/issues/<spec>/sub_issues?per_page=100' --jq '.[]
  | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0)
  | "#\(.number) \(.title)"'
```

## Pull requests como superfície de triagem

**PRs as a request surface: no.** _(A skill `/triage` lê esta flag.)_ PRs externos passam pela revisão normal do GitHub.

## Quando uma skill disser "publique no issue tracker"

Crie uma GitHub Issue.

## Quando uma skill disser "busque o ticket relevante"

Leia a issue e os comentários dela.

## Operações de wayfinding

Usadas por `/wayfinder`. O **mapa** é uma issue com a label `wayfinder:map` e o corpo Notes / Decisions so far / Fog.

- **Ticket filho**: sub-issue do mapa com a label `wayfinder:<tipo>` (`research`, `prototype`, `grilling` ou `task`).
- **Fronteira**: a consulta acima, com o número do mapa; o primeiro na ordem do mapa vence.
- **Reivindicar**: `gh api repos/{owner}/{repo}/issues/<n>/assignees -f 'assignees[]=johnlaff'`, a primeira escrita da sessão.
- **Resolver**: comente a resposta, feche a issue e acrescente em `## Decisions so far` do mapa uma linha com o resumo e o link.
