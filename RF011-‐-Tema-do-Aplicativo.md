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

<img alt="diagrama-sequencia-tema" src="https://github.com/user-attachments/assets/eb7c0377-cb83-4edb-86d5-2de26ed8dc24" />

<br>

O usuário abre o menu na tela inicial e o Drawer é exibido, mostrando a opção de alternar o tema.
O usuário aciona o switch para ativar o tema escuro ou voltar para o tema claro.
O Drawer envia a solicitação ao ThemeProvider e aplica imediatamente o novo tema em toda a interface e salva o tema atual (tema escuro/tema claro)