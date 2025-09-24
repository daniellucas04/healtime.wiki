| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | O sistema deve permitir que o usuário edite as informações de um medicamento previamente cadastrado. A funcionalidade possibilita alterar dados como nome, tipo, quantidade. Após a edição, o sistema deve atualizar o registro no banco de dados e refletir as mudanças na agenda de medicação.  |
| **Entradas**           | o usuário deve informar os campo que deseja alterar sendo eles uma _string_ válida para o nome do medicamento, um tipo de medicamento válido e um número inteiro válido para a quantidade de medicamento. |
| **Origem**             | Este requisito é executado sempre que o usuário tocar no botão de editar e tiver preenchido os campos que deseja alterar. |
| **Saída**              | Mensagem de sucesso ao atualizar o medicamento e redirecionamento para a tela inicial e Mensagem de erro em caso de falha na atualização|
| **Destino**            | Após encerrar a edição do medicamento, o aplicativo deve voltar para a tela inicial. |
| **Ação**               | O usuário acessa a tela de edição de um medicamento. O sistema carrega os dados atuais do medicamento nos campos do formulário. O usuário altera os campos desejados. Ao clicar em **Editar**: O sistema valida os dados e se válidos, atualiza o registro no banco caso contrário, exibe mensagem de erro.                |
| **Pré-condição**       | O medicamento deve estar previamente cadastrado no banco de dados. e o usuário deve selecionar corretamente o medicamento a ser editado.                                |
| **Pós-condição**       | O medicamento é atualizado no banco de dados com os novos valores e o usuário é redirecionado para a tela inicial com os dados atualizados.                  |
| **Efeitos colaterais** | Nenhum.

## Diagrama de sequência

<img width="768" height="535" alt="diagrama-sequencia-editar-medicamento" src="https://github.com/user-attachments/assets/55f69cb5-9aed-4e34-8857-077ee7d4fadf" />

<br>

Ao entrar na tela de edição os campos a serem alterados dos medicamento deve ser exibido
Após os campos que serão atualizados forem preenchidos e o tocar no botão editar. O controller deverá receber os dados e instânciar um objeto da classe `Medication` para atualizar os dados e logo após instânciar um objeto do tipo `MedicationDao`. Ao instânciar os objetos deverá utilizar o método `update`, passando como entrada o objeto da classe `Medication`. No fim da operação, o usuário será redirecionado para a página inicial