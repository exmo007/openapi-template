# openapi-template
API Fictícia: “User Management API”

O template acima foi aplicado a uma API fictícia de gerenciamento de usuários.
Foram documentados:

/users (GET): retorna lista de usuários

/users (POST): cria um novo usuário

/auth/login (POST): gera token de autenticação

Esse exemplo mostra como o template pode ser reutilizado em qualquer API REST.
Este trabalho apresenta um template de documentação baseado na especificação OpenAPI 3.0.3, desenvolvido para servir como modelo reutilizável em diferentes projetos de APIs. O objetivo é garantir padronização, clareza, manutenção simplificada e consistência entre equipes de desenvolvimento.

O template está dividido nas seguintes seções:

Info

Contém informações gerais da API, como título, descrição, versão e contatos da equipe responsável.
Essa seção é importante para identificar o projeto e facilitar a comunicação entre desenvolvedores.

Servers

Lista os ambientes de execução possíveis da API, como:

produção

homologação

desenvolvimento

Dessa forma, o mesmo template pode ser adaptado rapidamente para vários projetos.

Paths

Define os endpoints da API, incluindo:

métodos HTTP (GET, POST etc.)

parâmetros

corpo da requisição

respostas

No template, incluímos exemplos completos como /users e /auth/login.

Components

Essa seção reúne elementos reutilizáveis, como:

schemas (modelos de dados)

respostas padrão

esquemas de segurança

Isso evita repetição e aumenta a consistência.

Security

Incluímos dois padrões de autenticação amplamente usados:

Basic Auth

Bearer Token (JWT)

Eles podem ser habilitados ou removidos conforme a necessidade do projeto.

Tags e ExternalDocs

As tags organizam os endpoints por categoria, facilitando a navegação.
A seção externalDocs permite vincular documentações complementares ou guias externos.

Aplicação e Testes

O template foi aplicado a uma API fictícia de gerenciamento de usuários.
Com isso, validamos que:

todas as seções do OpenAPI estão presentes

o documento funciona em ferramentas como Swagger Editor e Insomnia

o template pode ser facilmente adaptado para qualquer API REST

Após testes e ajustes, o template final está pronto para ser utilizado em novos projetos.
