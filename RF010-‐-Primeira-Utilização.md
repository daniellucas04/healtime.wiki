| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito é iniciado quando o aplicativo é aberto pela primeira vez após a instalação. O sistema deve detectar que não há perfil de usuário cadastrado e iniciar o fluxo de apresentação das principais funcionalidades. Ao término do tutorial o usuário deverá informar dados básicos como nome e idade para o primeiro cadastro no aplicativo.  |
| **Entradas**           | Deverá ser exibida uma breve aprensentação sobre as principais funcionalidades do sistema, ao término da apresentação o usuário deve informar uma _string_ válida para o nome e uma data válida para a idade para que seja realizado o primeiro cadastro de pessoa da aplicação. |
| **Origem**             | Este requisito é executado automaticamente quando o aplicativo é iniciado e o banco de dados não contém informações de perfil do usuário. |
| **Saída**              | Um novo perfil de usuário é criado e armazenado no banco de dados local.  |
| **Destino**            | Após o cadastro, o usuário é redirecionado para a tela inicial do aplicativo. |
| **Ação**               | Ao iniciar o aplicativo pela primeira vez, será exibido para o usuário uma breve apresentação das funcionalidades principais do sistema. A apresentação deve conter 5 telas: <br> **Apresentação da página inicial** <br> **Apresentação da página de cadastro de medicamento** <br> **Apresentação das formas de notificações para um medicamento** <br> **Apresentação dos estados dos medicamentos na tela inicial** <br> **Apresentação da tela de criação de usuários** <br> A apresentação, deve possuir um botão no lado inferior esquerdo com o texto "Pular", permitindo o usuário pular a apresentação. Após finalizar a apresentação: <br> **O usuário deve informar na primeira tela do cadastro de pessoa:** Uma _string_ válida para o nome da pessoa <br> **O usuário deve selecionar na segunda tela do cadastro de pessoa:** Uma data válida para a data de nascimento da pessoa <br> |
| **Pré-condição**       | O usuário deve inicializar o aplicativo pela primeira vez                 |
| **Pós-condição**       | O perfil do usuário é salvo para uso em outras partes do aplicativo.      |
| **Efeitos colaterais** | O aplicativo passa a exibir informações e funcionalidades conforme o perfil criado. |

## Diagrama de sequência

<img alt="diagrama-sequencia-medicamento-cadastro" src="https://github.com/user-attachments/assets/bbf68110-4a17-4305-95b6-9401d18b80a5" />

<br>

Quando o usuário acessar o aplicativo o sistema irá verificar se o esse é o primeiro acesso.

Caso seja o primeiro acesso, o app exibe o tutorial de 5 telas com botão "Pular" e após o tutorial (ou pulo), o usuário informa nome e data de nascimento cadastrando um novo usuário. E caso não seja o primeiro acesso o sistema irá te redirecionar a HomePage sem que seja necessário ver o tutorial e criar um novo usuário.