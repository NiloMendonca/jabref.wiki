# Tabela de decisões/condições 

### Icon Theme
| Teste | D | Condição | Situação para true | Situação para false | 
|--|--|--|--|--|
|getDefaultGroupColorsTest| 62 | Color == Color.web("#8a8a8a") | Color == Color.web("#8a8a8a") | Color != Color.web("#8a8a8a") |
|findIconTest| 67 | ICON_NAMES.isEmpty() | Se a lista de ícones não estiver vazia | Se a lista de ícones estiver vazia |
|findIconTest| 70 | ICON_NAMES.contains(code) | Se tiver algum ícone com o código igual ao código da entrada | Se não tiver nenhum ícone com o código igual ao código da entrada |
|getIconUrlTest| 106 | !KEY_TO_ICON.containsKey(key) | Se não tiver nenhum ícone com o nome da entrada | Se tiver algum ícone com o código da entrada |

|Teste| Caso de teste | Entrada | Saída esperada |
|--|--|--|--|
|getDefaultGroupColorsTest| 1 | - | Color.web("#8a8a8a") |
|findIconTest| 2 | code = "MOLECULE", color = Color.web("#8a8a8a") | Optional[org.jabref.gui.icon.InternalMaterialDesignIcon@ |
|findIconTest| 3 | code = "", color = Color.web("#8a8a8a") | Optional.empty |
|findIconTest| 4 | code = "MOLECULE", color = null | NullPointerException |
|findIconTest| 5 | code = null, color = null | NullPointerException |
|getIconUrlTest| 6 | name = "teste" | "/external/red.png" |
|getIconUrlTest| 7 | name = "jabrefIcon16" | "/external/JabRef-icon-16.png" |