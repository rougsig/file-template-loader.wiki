Шаблоны должны размещаться в директории `.fileTemplates` в корне проекта, иначе они не подтянутся плагином. Либо в поддиректориях внутри `.fileTemplates` -> `.fileTemplates/GroupName`, что может пригодиться для их удобной организации.

Для создания шаблонов можно использовать какие угодно исходники, но нужно придерживаться **определенного формата файлов**, чтобы плагин мог правильно разобрать шаблон или их группу:

1. **Шаблон**. Файлы шаблонов должны называться по формату TemplateName`.kt.ft.`, где `.kt` - формат исходников для определения языка, `TemplateName` - любое название;
1. **Группа шаблонов**. Файлы с описанием группы шаблонов должны называться по формату GroupName`.json`, где `GroupName` - любое название, а `json` содержит структуру группы;
1. **Миксины**. Шаблоны могут содержать миксины `.mixin.json`, которые позволяют реализовать примеси по определенному условию;
1. **Глобальные константы**. Шаблоны могут содержать глобальные константы в файле `config.properties`.

### Шаблон

Может находиться как в корневой директории `.fileTemplates`, так и в подпапках с группами `.fileTemplates/GroupName`, содержит код с какими-то параметрами, которые либо подставятся автоматически или их нужно будет ввести вручную. Подробнее про формат файла с [шаблоном](Template-format). Например:

```kotlin
package ${PACKAGE_NAME}

import android.app.Activity

interface ${SIMPLE_NAME} {
    fun push(activity: Activity)
}
```

### Группа шаблонов

Группа позволяет описать группу `GroupName.json` шаблонов, которые будут создаваться одновременно. Например, в ней может создаваться несколько файлов в разных директориях. Подробнее про формат файла с [группой](Group-format). Например, самая простая группа `TemplateGroup.json` может выглядеть так:

```Json
{
  "templates": [
    {
      "contentFrom": "Coordinator.kt.ft",
      "variables": {
        "SIMPLE_NAME": "${FEATURE_NAME}Coordinator",
        "FILE_DIRECTORY": "/${APP_MODULE_BASE_DIRECTORY}/navigation/${FEATURE_NAME_LOWER_CASE}",
        "PACKAGE_NAME": "${ROOT_PACKAGE_NAME}.app.navigation.${FEATURE_NAME_LOWER_CASE}"
      }
    },
    {
      "contentFrom": "Navigator.kt.ft",
      "variables": {
        "SIMPLE_NAME": "${FEATURE_NAME}Navigator",
        "FILE_DIRECTORY": "/${NAVIGATION_MODULE_BASE_DIRECTORY}/${FEATURE_NAME_LOWER_CASE}",
        "PACKAGE_NAME": "${ROOT_PACKAGE_NAME}.app.${FEATURE_NAME_LOWER_CASE}"
      }
    }
  ]
}
```

### Миксины

В корневой папке `.fileTemplates` могут лежать миксины `.mixin.json`. Они позволяют реализовать глобальные примеси, которые применятся к конкретным типам файлам. Подробнее про формат файла с [миксинами](Mixin-format). Например, миксины `kotlin.mixin.json`, которые добавляют во все файлы расширения `kt.ft` определенные переменные, может выглядеть так:

```json
{
  "pattern": ".*.kt.ft",
  "variables": {
    "FILE_NAME": "${SIMPLE_NAME}.kt",
    "CLASS_NAME": "${PACKAGE_NAME}.${SIMPLE_NAME}",
    "SIMPLE_NAME": "${TEMPLATE_NAME_UPPER_CAMEL_CASE}",
    "PACKAGE_NAME": "${PACKAGE_NAME}${FILE_DIRECTORY_APPEND_DOT_CASE}"
  }
}
```

### Глобальные константы

В корневой папке `.fileTemplates` с шаблонами может лежать файл `config.properties` с глобальными константами, которые будут доступны во всех шаблонах. Подробнее про формат файла с [константами](Constants-format). Например, `config.properties` может выглядеть так:

```txt
NAVIGATION_MODULE_CLASS=ru.templateloader.app.di.module.NavigationModule
PACKAGE_BASE=ru.templateloader
APP_MODULE_BASE_DIRECTORY=app/src/main/kotlin/ru/templateloader/app
NAVIGATION_MODULE_BASE_DIRECTORY=navigation/src/main/kotlin/ru/templateloader/app
RELATIVE_SRC_DIRECTORY=src/main/res/layout
```