## Requisitos Funcionais

### RF001 - Cadastrar medicamento

Realizar o cadastro de um medicamento e informações adicionais informado pelo usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF002 - Listar medicamentos

A página inicial deve listar os medicamentos cadastrados pelo usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF003 - Editar Medicamento 

O usuário tem opção de editar o medicamento selecionado. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF004 - Remover medicamento

O usuário vai ter opção de excluir o medicamento selecionado. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF005 - Cadastrar usuário

O sistema vai permitir criação mais de um usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF006 - Listar usuários

O sistema vai permitir listar todos os usuários. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF007 - Editar usuários 

O sistema vai permitir editar o usuário selecionado. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF008 - Remover usuários 

O sistema vai permitir excluir usuários. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF009 - Alterar situação do medicamento 

O usuário consegue atualizar a situação do medicamento. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF010 - Primeira utilização

O aplicativo deve verificar se é a primeira inicialização no dispositivo em que está instalado. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF011 - Tema do aplicativo 

O usuário tem a opção de escolher o tema do aplicativo. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF012 - Compartilhamento de texto 

Para cada perfil, o aplicativo deve permitir que o usuário envie um texto com os dados dos medicamentos e agendamento. [Mais detalhes](Diagrama-de-Casos-de-Uso)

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
