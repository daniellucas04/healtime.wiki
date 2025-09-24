| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | O sistema deve permitir que o usuário delete as informações de um medicamento previamente cadastrado. o sistema deve atualizar a lista de registros no banco de dados e refletir as mudanças na agenda de medicação.  |
| **Entradas**           | Sem entrada. |
| **Origem**             | Este requisito é executado sempre que o usuário tocar no botão de excluir. |
| **Saída**              | Mensagem de sucesso ao excluir o medicamento e redirecionamento para a tela inicial e Mensagem de erro em caso de falha na exclusão|
| **Destino**            | Após encerrar a exclusão do medicamento, o aplicativo deve voltar para a tela inicial. |
| **Ação**               | O usuário acessa a tela de edição de um medicamento. Ao clicar em **Excluir**: O sistema solicita confirmação e Se confirmado, remove o medicamento.                |
| **Pré-condição**       | O medicamento deve estar previamente cadastrado no banco de dados. e o usuário deve selecionar corretamente o medicamento a ser excluido.                                |
| **Pós-condição**       | O medicamento é removido do banco de dados e o usuário é redirecionado para a tela inicial com os dados atualizados.                  |
| **Efeitos colaterais** | Nenhum.

## Diagrama de sequência

<img width="654" height="499" alt="diagrama-sequencia-excluir-medicamento" src="https://github.com/user-attachments/assets/51be4266-8aed-4c88-9636-ba8eef07539f" />

<br>

Ao entrar na tela de edição o botão de excluir aparecerá.
Ao tocar no botão excluir. O controller deverá receber os dados e instânciar um objeto da classe `Medication` para remover os dados e logo após instânciar um objeto do tipo `MedicationDao`. Ao instânciar os objetos deverá utilizar o método `delete`, passando como entrada o objeto da classe `Medication`. No fim da operação, o usuário será redirecionado para a página inicial