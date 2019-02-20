Шаблоны должны размещаться в директории `.fileTemplates` в корне проекта, иначе они не подтянутся плагином. Либо в поддиректориях внутри `.fileTemplates`, что может пригодиться для их удобной организации.

Для создания шаблонов можно использовать какие угодно исходники, но нужно придерживаться определенного формата файлов, чтобы плагин мог правильно разобрать шаблон или их группу:

1. Файлы шаблонов должны называться по формату TemplateName`.kt.ft.`, где `.kt` - формат исходников для определения языка, `TemplateName` - любое название;
1. Файлы с описанием группы шаблонов должны называться по формату TemplateGroup`.group.json`, где `TemplateGroup` - любое название, а `group.json` - тип группы. Название группы задается внутри файла в поле `name`.

Например:
```Json
{
  "name": "Repository",
  "templates": [
    {
      "template": "Repository.kt",
      "fileName": "${FLOW_NAME}Repository"
    },
    {
      "template": "RepositoryImpl.kt",
      "fileName": "${FLOW_NAME}RepositoryImpl"
    },
    {
      "template": "RepositoryBindings.kt",
      "fileName": "${FLOW_NAME}RepositoryBindings",
      "directory": "di"
    }
  ]
}
```

Также в папке с шаблонами должен лежать файл `config.properties` с глобальными параметрами, которые требуются плагину для генерации файлов. [Подробнее](Properties).

Зарезервированы следующие параметры:
* NAME
* PACKAGE_NAME
* PACKAGE_BASE
* PROJECT_NAME

При этом для корректной работы в файле нужно указать только две из них:
```
PACKAGE_BASE=com.github.rougsig
PROJECT_NAME=filetemplateloader
```

Подробнее про формат файла с [шаблоном](Template-format) и [группой шаблонов](Group-format)