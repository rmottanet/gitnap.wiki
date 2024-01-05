O GitNap foi desenvolvido com foco em segurança, visando proteger seus dados e informações confidenciais. As seguintes medidas foram implementadas:

* **Ausência de credenciais codificadas (hardcoding):** O código-fonte do GitNap não contém credenciais de acesso, como tokens de autenticação ou senhas. Isso garante que informações sensíveis não sejam expostas inadvertidamente em caso de vazamento de código.
* **Utilização do gnome-keyring:** Atualmente, o GitNap emprega o `secret-tool` do gnome-keyring para armazenar tokens de autenticação de forma segura. Esta ferramenta fornece uma interface para gerenciar senhas e outras informações confidenciais dentro do sistema operacional, garantindo que as credenciais sejam preservadas em formato criptografado.
* **Planos para integração com outros cofres de senhas:** Estamos trabalhando em integrações com outras ferramentas populares de gerenciamento de senhas, como `pass` e `keyring`, para oferecer aos usuários maior flexibilidade e compatibilidade.

**Boas práticas de segurança:**

Recomenda-se que os usuários sigam as seguintes práticas para garantir a máxima segurança ao utilizar o GitNap:

* **Mantenha seu sistema operacional e ferramentas atualizados:** As atualizações de segurança corrigem vulnerabilidades que podem ser exploradas por atacantes.
* **Utilize senhas fortes e únicas:** Crie senhas complexas e exclusivas para cada serviço, evitando o reúso de senhas.
* **Configure adequadamente seu gerenciador de senhas:** Certifique-se de que seu gerenciador de senhas esteja configurado com uma senha mestra forte e que as chaves de criptografia sejam armazenadas com segurança.
* **Limite as permissões de acesso:** Conceda apenas as permissões mínimas necessárias para que o GitNap execute suas funções.
