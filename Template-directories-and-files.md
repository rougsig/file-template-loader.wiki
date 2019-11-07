Шаблоны должны размещаться в директории `.fileTemplates` в корне проекта, иначе они не подтянутся плагином. Либо в поддиректориях внутри `.fileTemplates`, что может пригодиться для их удобной организации.

Для создания шаблонов можно использовать какие угодно исходники, но нужно придерживаться определенного формата файлов, чтобы плагин мог правильно разобрать шаблон или их группу:

1. Файлы шаблонов должны называться по формату TemplateName`.kt.ft.`, где `.kt` - формат исходников для определения языка, `TemplateName` - любое название;
1. Файлы с описанием группы шаблонов должны называться по формату TemplateGroup`.json`, где `TemplateGroup` - любое название, а `json` содержит структуру группы.
1. Шаблоны могут содержать миксины (`mixin`), которые переопределяют глобальные параметры для всех шаблонов.

Например, группа `TemplateGroup.json` может выглядеть так:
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

Также в папке `.fileTemplates` с шаблонами может лежать файл `config.properties` с глобальными переменными, которые будут доступны во всех шаблонах.

Например, `config.properties` может выглядеть так:
```
NAVIGATION_MODULE_CLASS=ru.templateloader.app.di.module.NavigationModule
PACKAGE_BASE=ru.templateloader
APP_MODULE_BASE_DIRECTORY=app/src/main/kotlin/ru/templateloader/app
NAVIGATION_MODULE_BASE_DIRECTORY=navigation/src/main/kotlin/ru/templateloader/app
RELATIVE_SRC_DIRECTORY=src/main/res/layout
```

Подробнее про формат файла с [шаблоном](Template-format) и [группой шаблонов](Group-format)