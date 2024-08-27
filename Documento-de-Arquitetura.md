# Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Escola-X, desenvolvido nas disciplinas de Análise e Projeto de Sistemas, que possui como cliente principal a diretoria da escola.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso 
![lana drawio](https://github.com/Lanajessyca/controle-chaves2024-1/assets/163914970/a04d6932-43dc-48c0-a548-00cca9c5afff)
## 2.1 Atores de Casos de Uso
Ator|Descrição
|---|---------|
|Usuário|É o perfil comum de acesso ao sistema: alunos e terceirizados.|
|Servidor|Docentes e Técnicos Administrativos.|
|Vigilante|Perfil responsável por gerenciar posse das chaves.|
# 3. Visão logica
## 3.1 Classes
![Cópia de lanna drawio](https://github.com/user-attachments/assets/b5396be4-c83a-4609-a408-0451cc6fc602)



## 3.2 Colaboração entre classes
O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar dentro do sistema.
## 3.3 Cartão CRC 


![Captura de tela de 2024-08-20 16-08-53](https://github.com/user-attachments/assets/fe514e53-0a39-4940-a6d7-7863c7dcdec3)

### 3.2.2 Lógica das Responsabilidades
**Classes**: posse 

**Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.
- Verificar se o Usuário(matricula) existe.
- Criar objeto usuário com a matrícula repassada 
- Verificar se a chave(código) existe.
- Criar objeto Chave.
- Verificar se a chave está disponível.
- Verificar se o usuário tem autorização.
- Validar usuário com senha
- Add data de entrega da chave.
- Mudar a Chave para indisponível. 

**Responsabilidade**: devolver() - Retirar a posse da chave para um usuário.
- Verificar se a chave (código) existe.
- Pesquisar a chave informada.
- Add a data da devolução da chave.
- Mudar a chave para disponível.

**Responsabilidade**: Pesquisar() - Pesquisar a posse da chave.
- Se uma chave for informada, Verificar se a chave existe.
- Exibir os dados do Usuário que está com a chave.
- Caso contrário, se um usuário for informado, Verificar se esse usuário existe.
- Exibir os dados da Chave que está de posse do usuário.

**Responsabilidade**: emAberto() - Listar todas as chaves não devolvidas.
- Filtrar as posses que não tem data de devolução registradas.
- Retornar as posses que estão em aberto.

**Responsabilidade**: notificação () - Gerar notificação para todos os usuários que não devolveram as chaves.
- Identificação dos usuários.
- Geração da notificação do usuário que não devolveu a chave.

**Responsabilidade**: transferir () - Transferir a posse de um chave para outro usuário.
- Mudar a posse para outro usuário.
- Verificar se o usuário(matrícula) existe.