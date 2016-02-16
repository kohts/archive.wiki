# Введение
Это краткая инструкция пользователя по работе с архивом А. Ф. Котс,
реализованном на DSpace, в соответствии с [инструкцией] (https://github.com/kohts/archive/wiki/Archive-server-installation) (с учетом специально подготовленной [схемы метаданных] (https://github.com/kohts/archive/blob/master/trunk/data/sdm-archive.xml)).

# Поиск документов
## Общие правила поиска
1. В системе реализован полнотекстовый поиск (без учета русской морфологии - пока)
2. Поиск ведется как по каталогу архива (названиям документов, метаданным ассоциированным с документами), так и по тексту распознанных документов (содержащих в себе файлы html и/или pdf).
3. Для поиска одного слова достаточно ввести его в строку поиска ([Ватагин] (http://dspace54.archive.nathist.ru/xmlui/discover?query=%D0%92%D0%B0%D1%82%D0%B0%D0%B3%D0%B8%D0%BD))
4. Для учета разных окончаний достаточно добавить символ _*_ ([Ватагин*] (http://dspace54.archive.nathist.ru/xmlui/discover?query=%D0%92%D0%B0%D1%82%D0%B0%D0%B3%D0%B8%D0%BD*))
5. Для поиска точного сочетания слов (фразы) слова нужно взять в кавычки (["Докладная записка"] (http://dspace54.archive.nathist.ru/xmlui/discover?query=%22%D0%94%D0%BE%D0%BA%D0%BB%D0%B0%D0%B4%D0%BD%D0%B0%D1%8F+%D0%B7%D0%B0%D0%BF%D0%B8%D1%81%D0%BA%D0%B0%22))

## Поиск по периоду описи
Архив А.Ф Котс составлен из двух групп документов:
* фонда, описанного Новиковой Н.А. в конце 1990-х ([сопроводительная документация](https://www.dropbox.com/sh/plawjce2lbtzzku/AACkqdQfG9azt46-L6UP5sRba)) (документ нужно добавить в архив)
  * ["опись Новиковой Н.А."] (http://dspace54.archive.nathist.ru/xmlui/discover?query="опись Новиковой Н.А.")
  * ["inventory by Novikova N.A."] (http://dspace54.archive.nathist.ru/xmlui/discover?query="inventory by Novikova N.A.")
* фонда, описанного Калачевой И.П. в 2012 году (ОФ-15845)
  * ["опись Калачевой И.П."] (http://dspace54.archive.nathist.ru/xmlui/discover?query="опись Калачевой И.П.")
  * ["inventory by Kalacheva I.P."] (http://dspace54.archive.nathist.ru/xmlui/discover?query="inventory by Kalacheva I.P.")

## Поиск по фондовому номеру
Нужно ввести фондовый номер в строке поиска в двойных кавычках, например: ["ОФ-12430/51"] (http://dspace54.archive.nathist.ru/xmlui/discover?query="ОФ-12430/51")

## Поиск по месту хранения
Параллельно с учетом по фондовому номеру документы привязаны к местам хранения,
которые уникальны в рамках одной описи (см. поиск по периоду описи). Для поиска
по месту хранения нужно ввести его в строке поиска в двойных кавычках, например:
* ["Место хранения 217"] (http://dspace54.archive.nathist.ru/xmlui/discover?query="Место хранения 217")
* ["Storage item 217"] (http://dspace54.archive.nathist.ru/xmlui/discover?query="Storage item 217")

По номеру места хранения находится два документа: один в описи Новикой, другой в описи Калачевой.