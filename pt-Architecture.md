GitNap é um kit de ferramentas de automação modular baseado em Bash, projetado para simplificar interações com diversas plataformas de hospedagem Git. Sua arquitetura enfatiza a filosofia Unix: "Faça uma coisa e faça bem-feita", utilizando scripts pequenos e combináveis para lidar com fluxos de trabalho Git complexos.

## Camadas Arquiteturais
O projeto segue uma arquitetura em camadas que promove escalabilidade e separação de responsabilidades:

### A. Camada de Adaptadores
Esta camada contém scripts específicos por plataforma que interagem diretamente com as respectivas APIs. (`src/github/`, `src/gitlab/`, `src/bitbucket/`)
- **Consistência**: Todos os scripts seguem uma convenção de nomenclatura rigorosa: `{prefixo}-{entidade}-{ação}.sh` (ex: `gh-repo-create.sh`, `gl-pr-merge.sh`).
- **Isolamento**: Cada provedor fica isolado em seu próprio diretório, facilitando a adição de novas plataformas sem afetar as existentes.

### B. Camada de Orquestração
Esta camada fornece fluxos de trabalho de alto nível que podem abstrair o provedor subjacente ou combinar ações de múltiplas plataformas. (`src/gitnap/`)
- **Objetivo**: Fornecer uma interface unificada para tarefas comuns, como inicializar um repositório local e vinculá-lo a um remoto.

### C. Camada de Utilitários
Lógica compartilhada utilizada em todos os scripts para evitar duplicação de código (princípio DRY). (`src/utils/`)
- **`auth.sh`**: Gerencia tokens de autenticação e credenciais.
- **`endpoints.sh`**: Centraliza a construção de URLs das APIs para todas as plataformas suportadas.
- **`settings.sh`**: Trata configurações globais e variáveis de ambiente.
- **`format_pullrequest.sh`**: Padroniza descrições e títulos de PRs.

## Princípios Fundamentais

- **Modular e Idempotente**: Os scripts são projetados para serem executados múltiplas vezes com segurança, verificando estados existentes antes de agir.
- **Fail-Fast**: Os scripts utilizam `set -euo pipefail` para garantir que a execução pare imediatamente em caso de erros ou variáveis indefinidas.
- **Orientado a Ambiente**: A configuração é gerenciada principalmente por variáveis de ambiente, permitindo fácil integração em pipelines CI/CD.
- **Compatível com ShellCheck**: Todo o código é validado contra o ShellCheck para garantir Bash de alta qualidade e idiomático.

## Fluxo de Dados

**Invocação pelo Usuário**: Um usuário executa um script específico (ex: `./src/github/gh-repo-create.sh meu-novo-repo`).
**Configuração**: O script carrega `utils/settings.sh` e `utils/endpoints.sh` para inicializar o ambiente.
**Resolução de Endpoint**: O script chama `build_{provedor}_endpoint` para obter a URL correta da API.
**Interação com a API**: Usando `curl`, o script realiza a ação solicitada (POST, GET, DELETE, etc.) utilizando os tokens de `auth.sh`.
**Saída**: O script exibe o resultado (frequentemente JSON ou uma mensagem de sucesso) e encerra com um código de status apropriado.

## Roteiro Futuro

- **Ponto de Entrada CLI Unificado**: Desenvolvimento de um único comando `gitnap` para direcionar requisições aos sub-scripts apropriados.
- **Suporte Expandido a Provedores**: Adição de mais serviços de hospedagem Git (ex: Gitea, AWS CodeCommit).
- **Fluxos de Trabalho Avançados com PRs**: Suporte aprimorado para revisões de código automatizadas e mesclagens em múltiplos estágios.
