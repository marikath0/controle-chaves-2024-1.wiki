# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas a posse de chaves, desenvolvido nas disciplinas de analise e projeto de sistemas, que possui como cliente principal a diretoria do IFPI campus Angical.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso
![Diagrama sem nome drawio](https://github.com/marikath0/controle-chaves-2024-1/assets/163914348/c1ec6218-343b-4a92-b98e-c371929cc996)
## 2.1 Atores de Casos de Uso
|Ator|Descrição|
|----|-----|
|Usuário|É o perfil comum de acesso ao sistema: alunos e terceirizados.|
|Servidor|Docentes e Técnicos Administrativos.|
|Vigilante|Perfil responsável por gerenciar posse das chaves.|
## 2.2 Descrições de Casos de Uso
|Caso de Uso|Descrição|
|-----|------|
|Cadastrar posse da chave|cadastra a entrega da chave para um usuário, informa a data e hora.|
|Retirar posse da chave|cadastrar a devolução da chave, informando data e hora.|
|Manter chave|Permite cadastrar, atualizar, deletar e listar a posse da chave.|
|Consultar posse da chave|Permite que os usuários visualizem com quem está a chave|
|Solicitar autorização|Permite que o usuário solicite a posse.|
|Autorizar posse da chave|liberar a posse para um usuário.|
|Transferir posse das chaves|transferir a posse para outro usuário. |
# 3. Visão Lógica
## 3.1 Classe
![Diagrama de classe drawio (1)](https://github.com/user-attachments/assets/ea2e58a4-f18e-4eb3-a470-a58e22e6de4c)
## 3.2 Colaboração entre Classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
### 3.2.1 Cartão CRC
![Captura de tela de 2024-08-20 16-08-06](https://github.com/user-attachments/assets/98853473-e95d-4257-bf6a-d84852075806)

### 3.2.2 Lógica das Responsabilidades
**Classe**: Posse
**Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.
- Verificar se o usuário(matricula) existe.
- Criar objeto usuário.
- Verificar se a chave(código) exite.
- Criar objeto chave.
- Verificar se a chave está disponível.
- Verificar se o usuário tem autorização.
- Validar usuário com senha.
- Add data de entrega da chave.
- Mudar a Chave para indisponível.

**Responsabilidade**: devolver() - Retirar a posse da chave de um usuário.
- Verificar se a chave(código) existe.
- Add data de devolução da chave.
- Mudar a Chave para disponível.

**Responsabilidade**: pesquisar() - Pesquisar a posse da chave.

- Se uma chave for informada, verificar se a chave(código) existe.
- Exibir os dados do Usuário que está com a chave.
- caso contrario, se um usuário for informado, verificar se esse usuário existe.
- Exibir os dados da Chave que está de posse do usuário.

**Responsabilidade**: emAberto() - Listar todas as chave não devolvidas.
- Filtrar as posses que não tem devolução registradas.
- Retornar as posses que estão em aberto.

**Responsabilidade**: notificação() - Gerar notificação para todos os usuários que não devolveram as chaves.
- Verificar se a posse foi devolvida, se não, gerar notificação para entregar.

**Responsabilidade**: transferir() - Transferir a posse de uma chave para outro usuário.
- Verificar a posse de um usuário.
- Verificar o usuário que vai receber a posse.
- Transferir a posse. 
