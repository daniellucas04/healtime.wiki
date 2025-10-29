| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | O sistema deve permitir que o usuário delete as informações de um usuário previamente cadastrado. o sistema deve atualizar a lista de registros no banco de dados.  |
| **Entradas**           | Sem entrada. |
| **Origem**             | Este requisito é executado sempre que o usuário tocar no botão de excluir. |
| **Saída**              | Mensagem de sucesso ao excluir o usuário e redirecionamento para a tela inicial e Mensagem de erro em caso de falha na exclusão|
| **Destino**            | Após encerrar a exclusão do medicamento, o aplicativo deve voltar para a tela inicial. |
| **Ação**               | O usuário acessa a tela de edição de um usuário. Ao clicar em **Excluir**: O sistema solicita confirmação e Se confirmado, remove o medicamento.                |
| **Pré-condição**       | O medicamento deve estar previamente cadastrado no banco de dados, o usuário deve selecionar corretamente o usuário a ser excluído e ele não pode ser o único usuário cadastrado.                                |
| **Pós-condição**       | O usuário é removido do banco de dados e o usuário é redirecionado para a tela inicial de usuários com os dados atualizados.                  |
| **Efeitos colaterais** | Nenhum.

## Diagrama de sequência

<img width="515" height="500" alt="diagrama-sequencia-excluir-user" src="https://github.com/user-attachments/assets/291d7e57-9e3a-4ba0-b820-9da60c474ae6" />

<br>

Ao entrar na tela de edição o botão de excluir aparecerá.
Ao tocar no botão excluir. O controller deverá receber os dados e instânciar um objeto da classe `User` para remover os dados e logo após instânciar um objeto do tipo `UserDao`. Ao instânciar os objetos deverá utilizar o método `delete`, passando como entrada o objeto da classe `User`. No fim da operação, o usuário será redirecionado para a página inicial