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

<img width="525" height="331" alt="compartilhamento" src="https://github.com/user-attachments/assets/afd1554a-ff0e-4654-837a-952137e01b0f" />

<br>

Ao acessar a tela inicial, o usuário visualiza a lista de medicamentos cadastrados, cada um representado por um _card_ exibido pelo componente `MedicationsCard`.

Cada _card_ contém informações sobre o medicamento, incluindo nome, tipo, quantidade, horário e status. No canto direito de cada card há um ícone de compartilhamento (ícone de envio).

O processo ocorre conforme as etapas abaixo:

- A tela inicial (TelaInicial) exibe os medicamentos cadastrados através do componente `MedicationsCard`.
Este componente recebe os dados de medicamentos (lista de items) e constrói dinamicamente um _card_ para cada registro.

- O usuário pressiona o botão de compartilhamento em um dos cards. Essa ação dispara o método interno `_shareMedication(medication)`.

O método `_shareMedication()` é executado:

- Obtém as informações do medicamento (nome, data e hora).

- Monta uma mensagem de texto amigável com o formato:

```
Olá Usuário! Você possui um medicamento agendado.

- PARACETAMOL (28/10/2025) às 14:00
```

A mensagem é enviada ao serviço SharePlus através do método `SharePlus.instance.share(ShareParams)`, que encapsula o texto e o título “Compartilhar medicamento agendado”.

O SharePlus chama a interface nativa do sistema operacional (Android/iOS), solicitando ao sistema que exiba o menu padrão de compartilhamento.

O sistema exibe as opções disponíveis de compartilhamento, como WhatsApp, Telegram, E-mail, Mensagens, etc.

O usuário escolhe o aplicativo de destino e envia a mensagem.
O sistema realiza o compartilhamento usando o app escolhido.

Após a operação é encerrando o processo de compartilhamento.
A tela inicial permanece inalterada, permitindo que o usuário continue navegando normalmente.
