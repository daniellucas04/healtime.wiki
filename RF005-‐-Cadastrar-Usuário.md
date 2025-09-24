| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito é iniciado quando o usuário toca no botão para adicionar um novo usuário. O usuário deve informar na tela de cadastro passo a passo o nome e data de nascimento do usuário.  |
| **Entradas**           | O usuário deve informar uma _string_ válida para o nome do usuário e uma data válida para a data de nascimento do usuário |
| **Origem**             | Este requisito é executado sempre que o usuário tocar no botão de cadastrar usuário |
| **Saída**              | Dados do medicamento armazenados no banco de dados.                       |
| **Destino**            | Após encerrar o cadastro do usuário, o aplicativo deve voltar para a tela inicial |
| **Ação**               | **O usuário deve informar na primeira tela do cadastro:** Uma string válida para o nome do usuário <br> **O usuário deve informar na segunda tela do cadastro:** Uma data válida para a data de nascimento do usuário.                |
| **Pré-condição**       | O usuário deve acessar a tela de cadastro de usuário.                                |
| **Pós-condição**       | O usuário é salvo e estará disponível para listagem.                  |
| **Efeitos colaterais** | Nenhum.                                                                   |

## Diagrama de sequência

<img width="478" height="263" alt="diagrama-sequencia-cadastrar-user" src="https://github.com/user-attachments/assets/715e80a7-6d1a-440f-85a6-375f3b512966" />

<br>

Ao entrar na tela de cadastro o `primeiro passo` deve ser exibido:
- Após inserção da entrada e tocar no botão próximo, o `segundo passo` deve ser exibido.

Após todas os passos serem preechidos e o tocar no botão finalizar. O controller deverá receber os dados e instânciar um objeto da classe `User` para popular os dados e logo após instânciar um objeto do tipo `UserDao`. Ao instânciar os objetos deverá utilizar o método `insert`, passando como entrada o objeto da classe `User`. No fim da operação, o usuário será redirecionado para a página inicial de usuários

