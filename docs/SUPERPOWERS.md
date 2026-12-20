# Superpowers no Hub

## O que esta integração significa

[Superpowers](https://github.com/obra/superpowers) é um framework de skills e metodologia para agentes de desenvolvimento. Ele não é uma biblioteca executada pela API e não deve ser adicionado ao `.csproj`, ao `package.json` da aplicação ou à imagem Docker.

A integração do Hub é feita em duas camadas:

1. o harness do agente instala o plugin oficial e disponibiliza as skills;
2. `AGENTS.md` registra o contexto, os guardrails e os critérios específicos deste projeto.

Assim, o Superpowers fornece o processo reutilizável e o Hub mantém apenas as decisões próprias do domínio, da segurança, dos testes e do deploy.

## Instalação por harness

A instalação é feita uma vez no ambiente do agente e varia conforme o harness. Consulte as instruções atuais do repositório oficial antes de instalar, porque os marketplaces e os nomes de configuração podem mudar.

- **Claude Code:** instale `superpowers` pelo marketplace oficial ou pelo marketplace do projeto.
- **Codex App:** procure `Superpowers` na área de Plugins e instale a extensão oficial.
- **Codex CLI:** procure `superpowers` no gerenciador de plugins.
- **OpenCode:** configure o plugin Git oficial conforme a versão do OpenCode; V1 e V2 usam chaves diferentes.
- **Outros harnesses suportados:** use a seção de instalação correspondente no [README oficial](https://github.com/obra/superpowers#installation).

Depois da instalação, abra uma sessão nova e confirme que o agente consegue listar ou invocar a skill `using-superpowers`. A skill de bootstrap deve carregar no início da sessão; apenas copiar arquivos de skills para o projeto não é uma instalação equivalente.

Se o harness não permitir instalar plugins, use este documento e o `AGENTS.md` como fallback manual. Nesse caso, declare a limitação na validação da tarefa.

## Fluxo adotado no Hub

| Momento | Skill/processo | Evidência esperada no Hub |
| --- | --- | --- |
| Entender a solicitação | `brainstorming` | escopo, critérios de aceite e decisões registradas |
| Preparar a execução | `writing-plans` | plano com arquivos, dependências, testes e rollback |
| Implementar regra | `test-driven-development` | teste RED, implementação mínima GREEN e refatoração |
| Diagnosticar falha | `systematic-debugging` | hipótese, evidência, causa raiz e correção verificável |
| Confirmar entrega | `verification-before-completion` | comandos executados e resultados, sem alegações sem evidência |
| Revisar e entregar | `requesting-code-review` / `finishing-a-development-branch` | diff revisado, documentação atualizada e decisão de PR/merge |

## Adaptação às regras do projeto

As skills são gerais; o contexto do Hub continua obrigatório:

- uma mudança de banco precisa de migration PostgreSQL e teste de aplicação;
- dados de usuários e notificações devem ser isolados pelo usuário autenticado;
- novas regras precisam de testes unitários e endpoints relevantes precisam de integração;
- mudanças de autenticação, autorização, dados, secrets ou exposição exigem atualização de `SECURITY.md`;
- mudanças de build, CI, container, release ou deploy exigem atualização de `docs/CI-CD.md`;
- `README.md` permanece o índice principal e `CHANGELOG.md` registra a alteração em `Unreleased`.

## Testes de processo

O Superpowers recomenda validar mudanças de skills com cenários antes/depois. Para este repositório, a validação principal continua sendo o comportamento do produto e do pipeline:

```bash
dotnet build HubGruposEstudo.slnx --configuration Release --no-restore
dotnet test tests/HubGruposEstudo.UnitTests --configuration Release --no-restore --verbosity normal
git diff --check
```

Uma skill ou instrução específica para o domínio do Hub deve permanecer em `AGENTS.md` ou na documentação do projeto. Não altere nem faça fork da biblioteca de skills upstream sem uma necessidade geral, evidência de comportamento e um plano de manutenção.

## Atualização e troubleshooting

- Fixe uma versão do plugin no ambiente quando a reprodutibilidade for importante.
- Após atualizar o plugin, inicie uma sessão nova e repita uma tarefa pequena de brainstorming antes de usar o fluxo em uma mudança crítica.
- Se uma skill não for acionada, confirme a instalação no harness, o bootstrap da sessão e a versão carregada antes de editar código do Hub.
- Problemas específicos do plugin devem ser reportados no repositório upstream; decisões específicas do Hub devem ser registradas neste repositório.
