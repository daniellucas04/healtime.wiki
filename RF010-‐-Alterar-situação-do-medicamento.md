| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | O sistema deve permitir que o usuário ajuste o estado de uma medicação agendada.  
O usuário pode marcar a dose como **Tomado**, **Atrasado** ou **Esquecido**, ou cancelar a ação.
  |
| **Entradas**           | O usuário deve escolher uma opção com o estado do medicamento desejado  |
| **Origem**             | Dados fornecidos pelo **usuário** através da interface de diálogo |
| **Saída**              | Atualização do campo `status` na tabela `medication_schedule` e nenhuma alteração se o usuário cancelar a ação.                       |
| **Destino**            | Após encerrar a mudança de estado, o aplicativo deve voltar para a tela inicial |
| **Ação**               | O usuário abre o diálogo de ajuste de estado da medicação. O sistema exibe as opções: **Tomado**, **Atrasado**, **Esquecido** e **Cancelar**. O usuário seleciona uma das opções: Se escolher **Tomado**, **Atrasado** ou **Esquecido** o banco de dados é atualizado com o novo status e o usuário é redirecionado para a tela inicial.
Se escolher **Cancelar**: O diálogo é fechado sem alterações.                |
| **Pré-condição**       | O medicamento devem estar previamente cadastrados no banco de dados e o usuário deve estar na tela inicial.                                |
| **Pós-condição**       | O status da dose é atualizado corretamente no banco de dados, o usuário visualiza a alteração refletida na tela inicial e caso a ação seja cancelada, nenhuma modificação é realizada.
.                  |
| **Efeitos colaterais** | Nenhum.                                                                   |

## Diagrama de sequência

<img width="898" height="415" alt="diagrama" src="https://github.com/user-attachments/assets/e15f16c5-4491-4f1a-9739-4a4eb28c979b" />

<br>

Ao acessar a interface de diálogo deve ser exibido:
- Uma interface de diálogo com as opções **Tomado**, **Atrasado**, **Esquecido** e **Cancelar**.

Após selecionar uma opção que seja **Tomado**, **Atrasado** ou **Esquecido**. O controller deverá receber os dados e instânciar um objeto da classe `MedicationSchedule` para popular os dados e logo após instânciar um objeto do tipo `MedicationScheduleDao`. Ao instânciar os objetos deverá utilizar o método `update`, passando como entrada o objeto da classe `MedicationSchedule`. No fim da operação, o usuário será redirecionado para a página inicial.
Caso a opção escolhida seja **Cancelar** o diálogo é fechado sem alterações.