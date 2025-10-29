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

<img width="927" height="697" alt="diagrama-sequencia-medicamento-cadastro" src="https://github.com/user-attachments/assets/9ceed099-020e-4209-bb9e-f86ee97b45d2" />

<br>

Ao entrar na tela de cadastro o `primeiro passo` deve ser exibido:
- Após inserção da entrada e tocar no botão próximo, o `segundo passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `terceiro passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `quarto passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `quinto passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `sexto passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `sétimo passo` deve ser exibido.

Após todas os passos serem preechidos e o tocar no botão finalizar. O controller deverá receber os dados e instânciar um objeto da classe `Medication` para popular os dados e logo após instânciar um objeto do tipo `MedicationDao`. Ao instânciar os objetos deverá utilizar o método `insert`, passando como entrada o objeto da classe `Medication`. No fim da operação, o usuário será redirecionado para a página inicial

