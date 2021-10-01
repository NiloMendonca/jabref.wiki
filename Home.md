# Tabela de decisões/condições 

### IconTheme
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

### JabRefIkonHandler
| Teste | D | Condição | Situação para true | Situação para false | 
|--|--|--|--|--|
| supports | 15 | (description != null) && description.startsWith("jab-") | description ser uma String válida, não nula e começar com "jab-" | description possuir valor null ou não iniciar com "jab-" |
| resolve | 20 | icon.description == description | O ícone com a descrição informada ser encontrado | O ícone com a descrição informada  não ser encontrado |
| getFontResource | 25 | Existir Font Resource | A URL retornada possuir o final "JabRefMaterialDesign.ttf" | A URL retornada não possuir o final "JabRefMaterialDesign.ttf" |
| getFontResourceAsStream | 30 | Existir Font Resource Stream | O InputStream retornado ser igual a "sun.nio.ch.ChannelInputStream@61e45f87" | O InputStream retornado ser diferente de "sun.nio.ch.ChannelInputStream@61e45f87" |
| getFontFamily | 35 | return == "JabRefMaterialDesign" | A String retornada ser igual a "JabRefMaterialDesign" | A String retornada ser diferente "JabRefMaterialDesign |