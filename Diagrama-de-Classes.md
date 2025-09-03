## Diagrama

<img width="1437" height="734" alt="diagrama-classe-medicamento" src="https://github.com/user-attachments/assets/750e44cc-5f9a-435d-b128-da90e912287d" />

## Classes

### MedicationDAO

#### Propriedades

- database: `object` → Instância de conexão do banco de dados
- table: `string` → Nome da tabela no banco de dados

#### Métodos

| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `Future<int> insert(Medication medication)` | Insere um novo medicamento no banco | `medication` → Objeto `Medication` com os dados a serem inseridos         | `int` → ID inserido ou 0 em caso de erro |
| `Future<int> update(Medication medication)` | Atualiza um medicamento no banco | `medication` → Objeto `Medication` com os dados a serem atualizados | `int` → ID atualizado ou 0 em caso de erro |
| `Future<int> delete(Medication medication)` | Deleta um medicamento no banco | `medication` → Objeto `Medication` a ser removido | `int` → ID do registro removido ou 0 em caso de erro |
| `Future<List<Medication>> getAll()` | Busca todos os registros do banco | N/A | `List<Medication>` → Uma lista com todos os registros na tabela ou `null` se não encontrar registros |
| `Future<Medication?> getById(int id)` | Busca apenas um registro do banco | `int` → ID do registro no banco | `Medication?` → O objeto do medicamento ou `null` se não encontrar o registro |

### Medication

#### Propriedades

- name: `string` → Nome do medicamento,
- type: `string` → Tipo do medicamento,
- frequencyType: `string` → Tipo de frequência,
- frequencyValue: `int` → Valor do tipo de frequência,
- duration: `int` → Duração do medicamento,
- quantity: `int` → Quantidade de medicamento,
- firstMedication: `string` → Primeira data para ministrar o medicamento,

#### Métodos
| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `Map<String, dynamic> toMap()` | Mapeia um objeto para `Map<String, dynamic>` | N/A | `Map<String, dynamic>` → Formato de mapeamento para interação com banco de dados |
| `Medication fromMap(Map<String, dynamic> map)` | Mapeia o formato `Map<String, dynamic>` para um objeto | `map` → Formato de mapeamento do banco de dados | `Medication` → objeto do medicamento |