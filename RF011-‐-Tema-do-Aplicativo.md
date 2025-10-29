| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito permite ao usuário escolher entre diferentes temas visuais do aplicativo. A escolha do tema deve ser aplicada imediatamente à interface e persistida para uso futuro.  |
| **Entradas**           | O usuário deve acionar um botão _switch/toggle_ que irá acionar o tema escuro. Por padrão o aplicativo irá iniciar com o tema claro. |
| **Origem**             | Este requisito é executado sempre que o usuário tocar no botão de alterar o tema do aplicativo |
| **Saída**              | Tema visual atualizado em toda a interface do aplicativo.                       |
| **Destino**            | Após alternar o tema, o aplicativo deve se manter no Drawer com o tema aplicado. |
| **Ação**               | **Na tela inicial** do aplicativo deve ser adicionado no canto superior direito um menu _hamburguer_ que irá acionar um _Drawer_. Ao acionar o _Drawer_, no seu header deve ser mostrado o nome do usuário que está atualmente ativo. No corpo do _Drawer_ deve haver uma linha (_Row_) com o texto "Tema escuro" e um botão _switch/toggle_ alinhados de maneira central no eixo horizontal que irá alternar entre o tema claro e escuro do aplicativo. |
| **Pré-condição**       | O aplicativo deve estar em execução e o usuário deve ter acesso ao Drawer.  |
| **Pós-condição**       | O novo tema é aplicado imediatamente e mantido entre sessões do aplicativo. |
| **Efeitos colaterais** | Alteração imediata das cores e estilos visuais em toda a aplicação. |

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

