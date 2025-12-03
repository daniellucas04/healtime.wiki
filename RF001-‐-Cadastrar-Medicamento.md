| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito é iniciado quando o usuário toca no botão para adicionar um novo medicamento. O usuário deve informar na tela de cadastro passo a passo o nome e tipo do medicamento, o tipo de frequência, o valor da frequência, a duração, a quantidade total de medicamento, a data e hora da primeira vez que o medicamento será ministrado, o usuário que ira usar o medicamento e a forma de notificação do medicamento. |
| **Entradas**           | O usuário deve informar uma _string_ válida para o nome do medicamento, um tipo de medicamento válido, um tipo de frequência válida, um número inteiro válido para o valor da frequência, um número inteiro válido para duração, um número inteiro válido para a quantidade de medicamento, uma data e hora válida para a primeira data de ministrar o medicamento, o usuário que ira usar o medicamento e a forma de notificação do medicamento. |
| **Origem**             | Este requisito é executado sempre que o usuário tocar no botão de cadastrar medicamento |
| **Saída**              | Dados do medicamento armazenados no banco de dados.                       |
| **Destino**            | Após encerrar o cadastro do medicamento, o aplicativo deve voltar para a tela inicial |
| **Ação**               | **O usuário deve informar na primeira tela do cadastro:** Uma string válida para o nome do medicamento <br> **O usuário deve selecionar na segunda tela do cadastro:** Uma opção válida de tipo de medicamento sendo eles exibidos como uma lista com as seguintes opções: Comprimido, Injeção, Gotas, Pomada, Inalador, Liquido <br> **O usuário deve selecionar na terceira tela do cadastro:** Uma opção válida de tipo de frequência sendo elas exibidas como uma lista com as seguintes opções: X vezes ao dia, De X em X horas, De X em X dias, De X em X semanas <br> **O usuário deve informar na quinta tela de cadastro:** um número inteiro válido para o valor da frequência <br> **O usuário deve informar na quinta tela de cadastro:** Um número inteiro válido para a duração <br> **O usuário deve informar na sexta tela de cadastro:** Um número inteiro válido para a quantidade total de medicamento <br> **O usuário deve informar na sétima tela de cadastro:** Uma data e hora válida para ministrar o medicamento pela primeira vez <br> **O usuário deve informar na oitava tela de cadastro:** Um Usuário que irá utilizar o medicamento. <br> **O usuário deve informar na nona tela de cadastro:** Qual será forma de notificação.             |
| **Pré-condição**       | O usuário deve acessar a tela de cadastro.                                |
| **Pós-condição**       | O medicamento é salvo e estará disponível para listagem.                  |
| **Efeitos colaterais** | Nenhum.                                                                   |

## Diagrama de sequência

<img width="928" height="788" alt="diagrama-sequencia-medicamento-cadastro" src="https://github.com/user-attachments/assets/02599c6e-4796-4110-a46d-6d200ff1baae" />

<br>

Ao entrar na tela de cadastro o `primeiro passo` deve ser exibido:
- Após inserção da entrada e tocar no botão próximo, o `segundo passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `terceiro passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `quarto passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `quinto passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `sexto passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `sétimo passo` deve ser exibido.
- Após inserção da entrada e tocar no botão próximo, o `oitavo passo` deve ser exibido.
- Após inserção da entrada e tocar no botão próximo, o `nono passo` deve ser exibido.

Após todas os passos serem preechidos e o tocar no botão finalizar. O controller deverá receber os dados e instânciar um objeto da classe `Medication` para popular os dados e logo após instânciar um objeto do tipo `MedicationDao`. Ao instânciar os objetos deverá utilizar o método `insert`, passando como entrada o objeto da classe `Medication`. No fim da operação, o usuário será redirecionado para a página inicial

