| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito permite ao usuário gerar e compartilhar informações de um medicamento cadastrado em formato de texto. O conteúdo deve incluir o nome do usuário, nome do medicamento e data e horário de administração do medicamento. Podendo ser compartilhado via aplicativos externos (WhatsApp, e-mail, etc.). |
| **Entradas**           | O usuário deve escolher um medicamento da lista e tocar no ícone "_send_rounded_" (Ícone de compartilhamento). |
| **Origem**             | Este requisito é executado sempre que o usuário toca no botão de compartilhamento dentro do card do medicamento escolhido na tela inicial. |
| **Saída**              | Um texto formatado com os dados do medicamento é gerado e enviado para o mecanismo de compartilhamento do sistema operacional. |
| **Destino**            | O aplicativo externo selecionado (ex: WhatsApp, e-mail, Telegram, etc.) recebe o texto para envio. |
| **Ação**               | Na tela inicial do aplicativo, onde os medicamentos são listado: <br> **O usuário toca no ícone de compartilhamento** (_send_rounded_) a função de formatação do texto recebe o medicamento escolhido para criar o texto de compartilhamento. O aplicativo chama o serviço `Share.share(text)` da biblioteca **Share Plus** que permite o compartilhamento do texto para aplicativos externos. |
| **Pré-condição**       | O medicamento deve estar cadastrado e listado na tela de detalhes.        |
| **Pós-condição**       | O texto com os dados do medicamento é disponibilizado para envio via aplicativo externo. |
| **Efeitos colaterais** | Nenhum.                                                                   |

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

