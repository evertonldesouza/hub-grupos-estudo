# Instruções para agentes

Este arquivo registra as convenções do Hub de Grupos de Estudo para agentes de desenvolvimento. Ele complementa as instruções do ambiente e as orientações do mantenedor; não substitui as regras do repositório.

## Objetivo do projeto

O Hub é uma API e interface web para trilhas de estudo, progresso, conquistas, trocas de conhecimento e notificações. A aplicação usa .NET 10, PostgreSQL, Entity Framework Core e uma separação em Domain, Application, Infrastructure e Web.

## Fluxo Superpowers

Quando o plugin Superpowers estiver disponível no harness, use a skill correspondente antes de executar a etapa:

1. **Ideia nova, escopo ambíguo ou mudança transversal:** `brainstorming` antes de propor código.
2. **Design aprovado:** `writing-plans` antes de editar arquivos.
3. **Implementação:** `test-driven-development`, mantendo o ciclo RED, GREEN e REFACTOR.
4. **Falha ou comportamento inesperado:** `systematic-debugging` antes de tentar correções.
5. **Antes de declarar concluído:** `verification-before-completion` com evidências reais.
6. **Revisão, entrega ou merge:** `requesting-code-review` e `finishing-a-development-branch` quando aplicável.

O plugin é instalado no harness do agente, não como dependência da aplicação. Não copie a biblioteca de skills para este repositório nem adicione um pacote de runtime para ela. Consulte [docs/SUPERPOWERS.md](docs/SUPERPOWERS.md) para a instalação e o fallback quando o harness não oferece o plugin.

## Guardrails de implementação

- Mantenha regras de negócio em Domain/Application e controllers finos.
- Acesso a dados deve passar por interfaces de repositório.
- Endpoints protegidos devem usar autenticação e autorização derivadas do usuário autenticado; nunca confie em um `UsuarioId` fornecido pelo cliente.
- Alterações no modelo persistido exigem migration PostgreSQL, revisão do snapshot e teste de aplicação da migration.
- Toda nova regra de negócio deve ter testes unitários; endpoints, autenticação, autorização e serialização devem ter integração quando aplicável.
- Não registre tokens, senhas, connection strings, hashes ou dados pessoais em código, fixtures, logs ou mensagens de erro.
- Atualize `README.md`, `CHANGELOG.md` e a documentação específica. Atualize `SECURITY.md` para mudanças de dados, autorização, secrets ou exposição de endpoints.
- Atualize `docs/CI-CD.md` para mudanças em build, pipeline, imagem, release ou deploy.
- Prefira mudanças pequenas e reversíveis. Não misture refatoração sem relação com a tarefa.

## Validação

Use, quando as ferramentas estiverem disponíveis:

```bash
dotnet restore HubGruposEstudo.slnx
dotnet build HubGruposEstudo.slnx --configuration Release --no-restore
dotnet test tests/HubGruposEstudo.UnitTests --configuration Release --no-restore --verbosity normal
node --check src/HubGruposEstudo.Web/wwwroot/app.js
git diff --check
```

Para mudanças de container ou integração local, valide também:

```bash
docker build --tag hub-grupos-estudo:local .
docker compose config
```

Se uma ferramenta não existir, registre a limitação e valide com o CI; não declare build ou teste como aprovado sem evidência.

## Definition of done

Antes de entregar uma mudança:

- o escopo e os critérios de aceite estão claros;
- o plano foi seguido ou as divergências foram registradas;
- testes novos e existentes passam, ou a falha está explicitamente documentada;
- migrations, configuração, autorização e rollback foram revisados;
- a documentação e o changelog refletem o comportamento real;
- o diff foi revisado por completo e não contém secrets, arquivos gerados indevidos ou coautoria não solicitada;
- a branch e o PR corretos foram preservados.
