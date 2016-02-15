# Введение
Это краткая инструкция пользователя по работе с архивом А. Ф. Котс,
реализованном на DSpace, в соответствии с [инструкцией] (https://github.com/kohts/archive/wiki/Archive-server-installation) (с учетом специально подготовленной [схемы метаданных] (https://github.com/kohts/archive/blob/master/trunk/data/sdm-archive.xml)).

# Поиск документов
## Поиск по периоду описи
Архив А.Ф Котс составлен из двух групп документов:
* фонда, описанного Новиковой Н.А. в конце 1990-х ([сопроводительная документация](https://www.dropbox.com/sh/plawjce2lbtzzku/AACkqdQfG9azt46-L6UP5sRba)) (документ нужно добавить в архив)
  * ["опись Новиковой Н.А."] (http://archive.nathist.ru/xmlui/discover?query="опись Новиковой Н.А.")
  * ["inventory by Novikova N.A."] (http://archive.nathist.ru/xmlui/discover?query="inventory by Novikova N.A.")
* фонда, описанного Калачевой И.П. в 2012 году (ОФ-15845)
  * ["опись Калачевой И.П."] (http://archive.nathist.ru/xmlui/discover?query="опись Калачевой И.П.")
  * ["inventory by Kalacheva I.P."] (http://archive.nathist.ru/xmlui/discover?query="inventory by Kalacheva I.P.")

## Поиск по фондовому номеру
Нужно ввести фондовый номер в строке поиска в двойных кавычках, например: ["ОФ-12430/51"] (http://archive.nathist.ru/xmlui/discover?query="ОФ-12430/51")

## Поиск по месту хранения
Параллельно с учетом по фондовому номеру документы привязаны к местам хранения,
которые уникальны в рамках одной описи (см. поиск по периоду описи). Для поиска
по месту хранения нужно ввести его в строке поиска в двойных кавычках, например:
* ["Место хранения 217"] (http://archive.nathist.ru/xmlui/discover?query="Место хранения 217")
* ["Storage item 217"] (http://archive.nathist.ru/xmlui/discover?query="Storage item 217")

По номеру места хранения находится два документа: один в описи Новикой, другой в описи Калачевой.

