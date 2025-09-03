## Base de dados

A base de dados do sistema deve possuir o nome `healtime`. Ela deve ser executada nativamente utilizando o SQLite instalado no aparelho.

## Diagrama

<img width="316" height="356" alt="Diagrama Relacional" src="https://github.com/user-attachments/assets/ffd5601f-f189-4b59-ab43-86d0b94b4b90" />

## Tabelas

Abaixo estão descritas as tabelas modeladas no banco.

### `medications`

| Nome da Coluna     | Tipo de Dado | Obrigatório | Descrição                                                                 |
|--------------------|--------------|-------------|---------------------------------------------------------------------------|
| `id`               | INTEGER      | Sim (PK)    | Identificador único do medicamento. Gerado automaticamente (autoincrement). |
| `name`             | TEXT         | Sim         | Nome do medicamento.                                                      |
| `type`             | TEXT         | Sim         | Tipo do medicamento (Comprimido, Injeção, Gotas, Pomada, Inalador, Líquido). |
| `frequency_type`   | TEXT         | Sim         | Tipo de frequência (Dias, Horas, Semanas, Vezes ao dia) |
| `frequency_value`  | NUMERIC      | Sim         | Valor numérico da frequência (8 -> "de 8 em 8 horas").                 |
| `duration`         | NUMERIC      | Sim         | Duração do tratamento (em dias). |
| `quantity`         | NUMERIC      | Sim         | Quantidade total do medicamento a ser administrada durante o tratamento. |
| `first_medication` | TEXT         | Sim         | Data e hora da primeira dose (formato `YYYY-MM-DDTHH:MM:SS`). |