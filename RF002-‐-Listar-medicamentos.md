| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito é iniciado quando o usuário acessa a tela inicial.  |
| **Entradas**           | Sem entrada |
| **Origem**             | Este requisito é executado sempre que o usuário acessar a tela inicial |
| **Saída**              | Lista paginada contendo Nome do Medicamento, Tipo do medicamento, Quantidade da Dose e Horário na qual a dose deve ser tomada, obtidos da tabela medications.                       |
| **Destino**            | Tela Inicial |
| **Ação**               | Ao acessar a tela inicial, o sistema recupera do banco de dados e exibe o Nome do Medicamento, Tipo do medicamento, Quantidade da Dose e Horário na qual a dose deve ser tomada e se não houver nenhum registro no banco exibe a mensagem "Nenhum registro encontrado.".                |
| **Pré-condição**       | O usuário deve acessar a tela inicial.                                |
| **Pós-condição**       | Nenhuma modificação nos dados e uma mensagem de aviso se não houver resultados.                  |
| **Efeitos colaterais** | Nenhum.                                                                   |

## Diagrama de sequência

<img width="392" height="285" alt="diagrama-sequencia-listar-medicamentos" src="https://github.com/user-attachments/assets/b8599d17-1e46-462b-b4e5-e6a385d53dab" />

<br>

Ao entrar na tela inicial o sistema consulta a tabela medications no banco de dados e exibe uma lista como todos os registros da tabela e caso não haja nenhum registro feito a tela inicial irá exibir a mensagem "Nenhum registro encontrado.".