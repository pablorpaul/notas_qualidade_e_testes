##### BDD Usuarios CRUD/Login

Funcionalidade: Cadastro de Novos Usuários
  Como um visitante do sistema
  Quero criar uma conta fornecendo nome, e-mail e senha
  Para que eu possa acessar as funcionalidades restritas

  Cenário: Cadastro realizado com sucesso
    Dado que eu não possuo uma conta no sistema
    Quando eu solicito o cadastro informando:
      | campo | valor               |
      | nome  | "João Silva"        |
      | email | "joao@email.com"    |
      | senha | "SenhaSegura123!"   |
    Então o sistema deve salvar o novo usuário com a senha criptografada
    E deve retornar uma mensagem de sucesso

  Cenário: Tentativa de cadastro com e-mail já existente
    Dado que já existe um usuário cadastrado com o e-mail "joao@email.com"
    Quando eu solicito o cadastro informando:
      | campo | valor               |
      | nome  | "João Outro"        |
      | email | "joao@email.com"    |
      | senha | "OutraSenha456!"    |
    Então o sistema não deve salvar o registro
    E deve retornar um erro informando que o e-mail já está em uso

  Cenário: Tentativa de cadastro com dados inválidos
    Quando eu solicito o cadastro informando:
      | campo | valor            |
      | nome  | ""               |
      | email | "email_invalido" |
      | senha | "123"            |
    Então o sistema não deve salvar o registro
    E deve retornar os erros de validação correspondentes

Funcionalidade: Autenticação de Usuário
  Como um usuário cadastrado
  Quero informar minhas credenciais
  Para obter acesso seguro ao sistema

  Cenário: Login efetuado com sucesso
    Dado que existe um usuário cadastrado com o e-mail "joao@email.com" e senha "SenhaSegura123!"
    Quando eu tento realizar o login com o e-mail "joao@email.com" e a senha "SenhaSegura123!"
    Então o sistema deve autenticar o usuário
    E deve gerar e retornar um token de acesso válido (JWT)

  Cenário: Login com senha incorreta
    Dado que existe um usuário cadastrado com o e-mail "joao@email.com" e senha "SenhaSegura123!"
    Quando eu tento realizar o login com o e-mail "joao@email.com" e a senha "SenhaErrada"
    Então o sistema deve recusar a autenticação
    E deve retornar uma mensagem de erro de credenciais inválidas

Funcionalidade: Consulta de Dados do Usuário
  Como um usuário autenticado
  Quero visualizar as informações do meu perfil
  Para conferir meus dados cadastrais

  Cenário: Visualizar perfil com sucesso
    Dado que estou autenticado no sistema com um token válido
    E meu usuário possui o nome "João Silva" e e-mail "joao@email.com"
    Quando eu solicito a consulta dos dados do meu perfil
    Então o sistema deve retornar meus dados (nome e e-mail)
    E não deve expor a minha senha (nem mesmo criptografada)

Funcionalidade: Atualização de Dados do Usuário
  Como um usuário autenticado
  Quero alterar meus dados cadastrais (nome, e-mail ou senha)
  Para manter minhas informações atualizadas

  Cenário: Alterar nome e e-mail com sucesso
    Dado que estou autenticado no sistema com o e-mail "joao@email.com"
    Quando eu solicito a alteração dos meus dados para:
      | campo | valor                  |
      | nome  | "João Silva Alterado"  |
      | email | "joao.novo@email.com"  |
    Então o sistema deve atualizar os dados no banco de dados
    E deve retornar o perfil atualizado

Funcionalidade: Exclusão de Conta
  Como um usuário autenticado
  Quero excluir a minha conta
  Para que meus dados sejam removidos do sistema

  Cenário: Exclusão de conta com sucesso
    Dado que estou autenticado no sistema com o e-mail "joao@email.com"
    Quando eu solicito a exclusão definitiva da minha conta
    Então o sistema deve remover os meus dados do banco de dados
    E deve invalidar o meu token de acesso atual