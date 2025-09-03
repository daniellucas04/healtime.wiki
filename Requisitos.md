## Requisitos Funcionais

### RF001 - Cadastrar medicamento

Realizar o cadastro de um medicamento e informações adicionais informado pelo usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

### RF002 - Listar medicamentos

A página inicial deve listar os medicamentos cadastrados pelo usuário. [Mais detalhes](Diagrama-de-Casos-de-Uso)

## Requisitos Não-Funcionais

### RNF001 - Confiabilidade

O aplicativo deve funcionar corretamente em modo offline, permitindo que todas as funcionalidades essenciais estejam disponíveis sem conexão com a internet

### RNF002 - Portabilidade

O aplicativo deve funcionar nos dispositivos Android (mínimo Android SDK 24) e IOS (mínimo 13), conforme as específicações do Framework [Flutter](https://docs.flutter.dev/reference/supported-platforms) na versão v3.35.2

### RNF003 - Manutenibilidade

O código fonte do aplicativo deve seguir boas práticas de separação de responsabilidades, seguindo o padrão `MVC + DAO`

