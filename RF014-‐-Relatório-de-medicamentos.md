| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito é iniciado quando o usuário acessa a tela "Relatório". O sistema deve exibir ao usuário um relatório completo dos medicamentos cadastrados. O objetivo é permitir que o usuário visualize de forma organizada seus medicamentos. |
| **Entradas**           | O usuário deve acessar a tela "Relatório". |
| **Origem**             | Este requisito é executado ao acessar a tela "Relatório" |
| **Saída**              | Relatório exibido na interface, apresentando os medicamentos cadastrados e suas informações associadas. |
| **Destino**            | Permanência na tela "Relatório" |
| **Ação**               | Na tela de relatório o sistema exibe o usuário atual seguido de duas seções: "Historico de medicamentos" e "Adesão ao horário de uso". Historico de medicamento exibe os medicamentos já cadastrados, ao selecionar um medicamento deverá ser exibido os detalhes sobre esse medicamento sendo aberto um modal que irá conter todos os horários e o estado daquele medicamento (Tomado, Atrasado ou Esquecido). Na seção de Adesão ao horário de uso será exibido badges demonstrando a quantidade de medicamentos que foram tomados, atrasados e esquecidos, permitindo uma visualização rápida se os horários definidos estão sendo seguidos com facilidade ou não. |
| **Pré-condição**       | Os medicamentos devem estar cadastrados e com horários definidos. |
| **Pós-condição**       | O usuário visualiza o relatório atualizado dos medicamentos cadastrados. |
| **Efeitos colaterais** | Nenhum. |

## Diagrama de sequência

<img width="690" height="574" alt="diagrama-sequencia-relatorio" src="https://github.com/user-attachments/assets/9292af83-5c51-4131-afe7-b051d718eac4" />

<br>

Ao entrar na tela de Relatório de medicamento, o usuário visualizará o histórico de medicamentos e a Adesão do horário de uso dos medicamentos.

O Usuário poderá clicar em um dos medicamentos no histórico para ver mais detalhes sobre ele.
