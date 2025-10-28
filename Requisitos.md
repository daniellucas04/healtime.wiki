## Requisitos Funcionais

### RF001 - Cadastrar medicamento

Realizar o cadastro de um medicamento e informações adicionais informado pelo usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF002 - Listar medicamentos

A página inicial deve listar os medicamentos cadastrados pelo usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF003 - Primeira Utilização

O aplicativo deve verificar se é a primeira inicialização no dispositivo em que está instalado.

Em caso positivo (primeira inicialização), o aplicativo deve apresentar uma mensagem amigável de boas vindas.

Em caso positivo, o aplicativo deve exibir de forma rápida as principais funcionalidades.

O aplicativo deve permitir que o usuário possa pular esta etapa (exibição das funcionalidades).

Em caso positivo, o aplicativo deve fazer o cadastro de dados iniciais, que é obrigatório.

### RF004 - Tema do aplicativo
O usuário deve ter a opção de escolher o tema do aplicativo.

As opções de tema devem incluir: Baseado no sistema operacional , Claro (light) e Escuro (dark).

### RF005 - Compartilhamento de texto 
Para cada perfil, o aplicativo deve permitir que o usuário copie um texto com os dados de um ou mais medicamentos agendados.

O aplicativo deve permitir também o compartilhamento deste texto (ex: para aplicativos de troca de mensagens).

O texto de compartilhamento deve ser similar ao exemplo: "Olá, Tiago. Você possui agendada a medicação Dipirona (1 comprimido) às 12:00 do dia 19 de novembro de 2024.".

### RF006 - Notificação de medicação
Ao cadastrar uma nova medicação, o aplicativo deve permitir que o usuário escolha como fazer a notificação das suas doses.

As opções de notificação devem incluir (mas não se limitar a): não notificar, notificar no horário, com adiantamento, com atraso, etc..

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
