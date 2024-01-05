O GitNap é um kit de ferramentas de automação baseado em Bash, desenvolvido para simplificar e automatizar interações com múltiplas plataformas de hospedagem Git. Ao interfacear diretamente com as APIs oficiais dos principais serviços de controle de versão — incluindo GitHub, GitLab e Bitbucket — o GitNap oferece uma interface de linha de comando unificada e intuitiva para executar de forma eficiente uma ampla gama de tarefas operacionais e de gerenciamento de repositórios.

Sua arquitetura segue a filosofia Unix: "Faça uma coisa e faça bem-feita", utilizando scripts pequenos e combináveis que encapsulam responsabilidades discretas. Esse design promove modularidade, capacidade de manutenção e reutilização, permitindo que os usuários encadeiem comandos de forma integrada e adaptem o kit de ferramentas para fluxos de trabalho Git complexos e com múltiplas etapas, sem sacrificar clareza ou controle.

## Como funciona?

O GitNap utiliza as ferramentas **jq** e **curl** para se comunicar com as APIs das plataformas de versionamento. O **jq** é responsável por processar as respostas JSON, extraindo as informações relevantes e formatando os resultados. O **curl** é usado para fazer requisições HTTP, permitindo a criação, edição, exclusão e outras operações nos repositórios.

## Por que usar o GitNap?

* **Automação:** Elimine tarefas repetitivas e economize tempo.
* **Eficiência:** Realize várias operações com poucos comandos.
* **Consistência:** Garanta que suas ações sejam padronizadas em diferentes repositórios.
* **Flexibilidade:** Adapte o GitNap às suas necessidades específicas por meio de sua configuração.
* **Abertura:** O código-fonte do GitNap está disponível publicamente, permitindo personalização e contribuições da comunidade.

## Principais Benefícios

* **Criação rápida de novos repositórios:** Defina os parâmetros e o GitNap cuida do resto.
* **Gerenciamento simplificado de repositórios existentes:** Edite nomes, descrições, adicione colaboradores e muito mais.
* **Integração com outras ferramentas:** O GitNap pode ser facilmente integrado aos seus fluxos de trabalho existentes.
