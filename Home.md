# Tabela de decisões/condições 

### Icon Theme
| D | Condição | Situação para true | Situação para false | 
|--|--|--|--|
| 62 | Color == Color.web("#8a8a8a") | Color == Color.web("#8a8a8a") | Color != Color.web("#8a8a8a") |
| 67 | ICON_NAMES.isEmpty() | Se a lista de ícones não estiver vazia | Se a lista de ícones estiver vazia |
| 70 | ICON_NAMES.contains(code) | Se tiver algum ícone com o código igual ao código da entrada | Se não tiver nenhum ícone com o código igual ao código da entrada |
| 106 | !KEY_TO_ICON.containsKey(key) | Se não tiver nenhum ícone com o nome da entrada | Se tiver algum ícone com o código da entrada |

| Test case | Input | Expected output |
|--|--|--|
| 1 | - | Color.web("#8a8a8a") |
| 2 | code = "MOLECULE", color = Color.web("#8a8a8a") | Optional[org.jabref.gui.icon.InternalMaterialDesignIcon@ |
| 3 | code = "", color = Color.web("#8a8a8a") | Optional.empty |
| 4 | code = "MOLECULE", color = null | NullPointerException |
| 5 | code = null, color = null | NullPointerException |
| 6 | name = "teste" | "/external/red.png" |
| 7 | name = "jabrefIcon16" | "/external/JabRef-icon-16.png" |