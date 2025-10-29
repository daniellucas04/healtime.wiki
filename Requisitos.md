## Requisitos Funcionais

### RF001 - Cadastrar medicamento

Realizar o cadastro de um medicamento e informações adicionais informado pelo usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF002 - Listar medicamentos

A página inicial deve listar os medicamentos cadastrados pelo usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF003 - Editar Medicamento 

Permitir a edição das informações de um medicamento existente. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF004 - Remover medicamento

Permitir a exclusão de um medicamento da lista de um usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF005 - Cadastrar usuário

Permitir que crie e gerencie múltiplos perfis de usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF006 - Listar usuários

Exibir a lista de todos os perfis de usuários cadastrados no aplicativo. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF007 - Editar usuários 

Permitir a edição das informações de um perfil de usuário existente [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF008 - Remover usuários 

Permitir a exclusão de um perfil de usuário e todos os seus dados associados. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF009 - Alterar situação do medicamento 

Permitir que o usuário marque um estado do medicamento como "tomado" ou "esquecido". [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF010 - Primeira utilização

Verificar se é o primeiro uso do aplicativo e guiar na criação do perfil do usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF011 - Tema do aplicativo 

Oferecer ao usuário a opção de escolher entre temas visuais. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF012 - Compartilhamento de texto 

Gerar e permitir o compartilhamento de um relatório textual dos medicamentos. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF013 - Notificações de medicamentos

Permitir que o usuário selecione se deseja receber notificações sobre o medicamento cadastrado. [Mais detalhes](Diagrama-de-Casos-de-Uso)

## Requisitos Não-Funcionais

### RNF001 - Confiabilidade

O aplicativo deve funcionar corretamente em modo offline, permitindo que todas as funcionalidades essenciais estejam disponíveis sem conexão com a internet

### RNF002 - Portabilidade

O aplicativo deve funcionar nos dispositivos Android (mínimo Android SDK 24) e IOS (mínimo 13), conforme as específicações do Framework [Flutter](https://docs.flutter.dev/reference/supported-platforms) na versão v3.35.2

### RNF003 - Manutenibilidade

O código fonte do aplicativo deve seguir o padrão arquitetural `MVC` + `DAO`, conforme descrito abaixo:

`Model (Modelo)`: Responsável por representar os dados e as regras de negócio da aplicação. Deve conter apenas a lógica essencial relacionada aos dados e estruturas de entidades e estados.

`View (Visão)`: Responsável pela apresentação da interface do usuário. Deve conter apenas elementos de exibição e interação, evitando qualquer lógica de negócio ou acesso direto a dados.

`Controller (Controlador)`: Atua como intermediário entre a View e o Model, processando as entradas do usuário, acionando a lógica de negócio no DAO e atualizando a View conforme necessário. Deve conter a lógica de controle da aplicação.

`DAO (Data Access Object)`: Responsável por encapsular todas as operações de acesso e persistência de dados (como consultas ao banco de dados). O uso do DAO promove a separação entre a lógica de negócio (Model) e os detalhes de acesso a dados, facilitando manutenções e alterações futuras no mecanismo de persistência.
