# Tabela de decisões/condições 

### Icon Theme
| D | Condição | Situação para true | Situação para false | 
|--|--|--|--|
| 62 | Color == Color.web("#8a8a8a") | Color == Color.web("#8a8a8a") | Color != Color.web("#8a8a8a") |
| 67 | ICON_NAMES.isEmpty() | Se a lista de ícones não estiver vazia | Se a lista de ícones estiver vazia |
| 70 | ICON_NAMES.contains(code) | Se tiver algum ícone com o código igual ao código da entrada | Se não tiver nenhum ícone com o código igual ao código da entrada |
| 106 | !KEY_TO_ICON.containsKey(key) | Se não tiver nenhum ícone com o nome da entrada | Se tiver algum ícone com o código da entrada |