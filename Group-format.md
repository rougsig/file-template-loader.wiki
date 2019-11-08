Описание, какие названия и формат должны иметь файлы с группами шаблонов.

### Формат названия файлов
`GroupName_1`.`json_2`.  

**Например**: FlowGroup.json, где 1 - FlowGroup, 2 - json. Это файл с группой шаблонов, который будет называться FlowGroup.

### Структура файла
В отличие от файла с шаблоном, файл с группой имеет четкую структуру:

```json
{
  "templates": [
    {
      "contentFrom": "TemplateExample.kt.ft",
      "variables": {
        "SIMPLE_NAME": "${FEATURE_NAME}TemplateExample",
        "FILE_DIRECTORY": "${FEATURE_NAME_LOWER_CASE}/${DATA_DIR_NAME}"
      }
    }
  ],
  "variables": {
    "CONSTANT1": "example"
  },
  "injectors": [
    {
      "text": "sample",
      "className": "${NAVIGATION_MODULE_CLASS}",
      "selector": "CLASS CLASS_BODY PsiElement(init)"
    }
  ]
}
```
Где:
* **templates** - массив с перечислением файлов, которые относятся к этой группе шаблонов, где:
  * **contentFrom** - полное название файла с шаблоном. Файл может находится как в текущей директории, так и в других поддиректориях и в корне;
  * **_variables_** - объект с переменными, которые будут использоваться в создаваемом файле. Есть зарезервированные переменные, которые позволяют настроить пути и другие параметры для создания шаблонов;
* **_variables_** - массив с константами, использующимися в данной группе шаблонов;
* **_injectors_** - перечисление так называемых "вхождений". Для некоторых групп шаблонов нужно не просто создать файл в текущей или поддиректории, но еще и вставить какой-то кусок кода в один из файлов в проекте, где:
  * **text** - кусок кода, который будет вставлен в файл, может содержать ссылки на параметры.
  * **_className_** - полное название класса, в который нужно вставить код из `text`, он будет найден автоматически. Например `ru.templateloader.app.di.module.NavigationModule`.
  * **_pathName_** - относительный путь от корня проекта. **Нужно использовать либо className, либо pathName, при указании обоих в приоритете будет className.**
  * **selector** - условие выбора места для вставки внутри класса, указанного в `className`. По сути это набор вершин `PSI Structure`. Подробнее про синтаксис селектора, и как его получить на [отдельной странице](PSI-Structure).

_Необязательные параметры структуры:_
* variables
* injectors
* className
* pathName

### Пример и описание

Разберем конкретный пример с группой, которая создает несколько файлов и инжектит кусок кода в существующий файл.

```json
{
  "templates": [
    {
      "contentFrom": "PreferencesStorage.kt.ft",
      "variables": {
        "SIMPLE_NAME": "${FEATURE_NAME}PreferencesStorage",
        "FILE_DIRECTORY": "${FEATURE_NAME_LOWER_CASE}/${DATA_DIR_NAME}"
      }
    },
    {
      "contentFrom": "Scope.kt.ft",
      "variables": {
        "SIMPLE_NAME": "${FEATURE_NAME}Scope",
        "FILE_DIRECTORY": "${FEATURE_NAME_LOWER_CASE}/${DI_DIR_NAME}"
      }
    },
    {
      "contentFrom": "Interactor.kt.ft",
      "variables": {
        "SIMPLE_NAME": "${FEATURE_NAME}Interactor",
        "FILE_DIRECTORY": "${FEATURE_NAME_LOWER_CASE}/${DOMAIN_DIR_NAME}"
      }
    },
    {
      "contentFrom": "Storage.kt.ft",
      "variables": {
        "SIMPLE_NAME": "${FEATURE_NAME}Storage",
        "FILE_DIRECTORY": "${FEATURE_NAME_LOWER_CASE}/${DOMAIN_DIR_NAME}"
      }
    },
    {
      "contentFrom": "ViewModel.kt.ft",
      "variables": {
        "SIMPLE_NAME": "${FEATURE_NAME}ViewModel",
        "FILE_DIRECTORY": "${FEATURE_NAME_LOWER_CASE}/${PRESENTATION_DIR_NAME}"
      }
    },
    {
      "contentFrom": "ViewState.kt.ft",
      "variables": {
        "SIMPLE_NAME": "${FEATURE_NAME}State",
        "FILE_DIRECTORY": "${FEATURE_NAME_LOWER_CASE}/${PRESENTATION_DIR_NAME}"
      }
    },
    {
      "contentFrom": "Fragment.kt.ft",
      "variables": {
        "SIMPLE_NAME": "${FEATURE_NAME}Fragment",
        "FILE_DIRECTORY": "${FEATURE_NAME_LOWER_CASE}/${PRESENTATION_DIR_NAME}"
      }
    },
    {
      "contentFrom": "AndroidLayout.xml.ft",
      "variables": {
        "SIMPLE_NAME": "fragment_${FEATURE_NAME_LOWER_SNAKE_CASE}",
        "FILE_NAME": "${SIMPLE_NAME}.xml",
        "FILE_DIRECTORY": "./${RELATIVE_SRC_DIRECTORY}"
      }
    },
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
  ],
  "variables": {
    "DATA_DIR_NAME": "data",
    "DI_DIR_NAME": "di",
    "DOMAIN_DIR_NAME": "domain",
    "PRESENTATION_DIR_NAME": "presentation"
  },
  "injectors": [
    {
      "text": "\nbind(${NAVIGATOR_SIMPLE_NAME}::class).toClass(${COORDINATOR_SIMPLE_NAME}::class)",
      "className": "${NAVIGATION_MODULE_CLASS}",
      "selector": "CLASS CLASS_BODY PsiElement(init)"
    },
    {
      "text": "\nimport ${NAVIGATOR_CLASS_NAME}",
      "className": "${NAVIGATION_MODULE_CLASS}",
      "selector": "IMPORT_LIST IMPORT_DIRECTIVE"
    },
    {
      "text": "\nimport ${COORDINATOR_CLASS_NAME}",
      "className": "${NAVIGATION_MODULE_CLASS}",
      "selector": "IMPORT_LIST IMPORT_DIRECTIVE"
    }
  ]
}
```

