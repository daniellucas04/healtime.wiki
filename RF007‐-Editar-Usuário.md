| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | O sistema deve permitir que o usuário edite as informações de um usuário previamente cadastrado. A funcionalidade possibilita alterar dados como nome e data de nascimento do usuário, o sistema deve atualizar o registro no banco de dados.  |
| **Entradas**           | O usuário deve informar os campo que deseja alterar sendo eles uma _string_ válida para o nome do usuário, e uma data válida para a data de nascimento do usuário. |
| **Origem**             | Este requisito é executado sempre que o usuário tocar no botão de editar e tiver preenchido os campos que deseja alterar. |
| **Saída**              | Mensagem de sucesso ao atualizar o usuário e redirecionamento para a tela inicial de usuárioa e Mensagem de erro em caso de falha na atualização|
| **Destino**            | Após encerrar a edição do usuário, o aplicativo deve voltar para a tela inicial de usuários. |
| **Ação**               | O usuário acessa a tela de edição de um usuário. O sistema carrega os dados atuais do medicamento nos campos do formulário. O usuário altera os campos desejados. Ao clicar em **Editar**: O sistema valida os dados e se válidos, atualiza o registro no banco caso contrário, exibe mensagem de erro.                |
| **Pré-condição**       | O usuário deve estar previamente cadastrado no banco de dados. e o usuário deve selecionar corretamente o medicamento a ser editado.                                |
| **Pós-condição**       | O medicamento é atualizado no banco de dados com os novos valores e o usuário é redirecionado para a tela inicial com os dados atualizados.                  |
| **Efeitos colaterais** | Nenhum.

## Diagrama de sequência

<img width="588" height="499" alt="diagrama-sequencia-editar-user" src="https://github.com/user-attachments/assets/8d2e3ea3-9737-4f9d-8d26-fe2fc6a2c323" />

<br>

Ao entrar na tela de edição os campos a serem alterados do usuário deve ser exibido
Após os campos que serão atualizados forem preenchidos e o tocar no botão editar. O controller deverá receber os dados e instânciar um objeto da classe `User` para atualizar os dados e logo após instânciar um objeto do tipo `UserDao`. Ao instânciar os objetos deverá utilizar o método `update`, passando como entrada o objeto da classe `User`. No fim da operação, o usuário será redirecionado para a página inicial de usuários