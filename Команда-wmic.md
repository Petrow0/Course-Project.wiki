## **Важно**

- **Помощната програма за команден ред на WMI (WMIC) е отхвърлена от Windows 10, версия 21H1 и от 21H1 полугодишно издание на канала на Windows Server. Тази помощна програма е заменена от Windows PowerShell за WMI (вижте [Глава 7—Работа с WMI](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/07-working-with-wmi) ). Това отхвърляне се прилага само за помощната програма за командния ред на WMI (WMIC); Самият Windows Management Instrumentation (WMI) не е засегнат.**

## ***Синтаксис***

```sh
wmic </parameter>
```

## ***Подкоманди***

| Подкоманда | Описание |
| ------ | ------ |
| class | Излиза от режима на псевдоним по подразбиране на WMIC за директен достъп до класове в WMI схемата. |
| path | Излиза от режима на псевдоним по подразбиране на WMIC за директен достъп до екземпляри в WMI схемата. |
| context | Показва текущите стойности на всички глобални превключватели. |
| [quit | exit] | Излиза от командната обвивка на WMIC. |

## ***Примери***

- За да покажете текущите стойности на всички глобални превключватели, въведете:

```sh
wmic context
```

- Изход, подобен на следните дисплеи:

```sh
NAMESPACE    : root\cimv2
ROLE         : root\cli
NODE(S)      : BOBENTERPRISE
IMPLEVEL     : IMPERSONATE
[AUTHORITY   : N/A]
AUTHLEVEL    : PKTPRIVACY
LOCALE       : ms_409
PRIVILEGES   : ENABLE
TRACE        : OFF
RECORD       : N/A
INTERACTIVE  : OFF
FAILFAST     : OFF
OUTPUT       : STDOUT
APPEND       : STDOUT
USER         : N/A
AGGREGATE    : ON
```

- За да промените идентификатора на езика, използван от командния ред, на английски (локален идентификатор 409), въведете:

```sh
wmic /locale:ms_409
```