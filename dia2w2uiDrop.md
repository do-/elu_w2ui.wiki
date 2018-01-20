Переходник для динамически загружаемых списочных полей.

Функция предназначена для перевода динамически (по <code>options.url</code>) обновляемых наборов справочных записей:
* из формата [http://eludia.ru/wiki/Sql_select_vocabulary словарей Dia.pm] (id/label)
* в формат [http://w2ui.com/web/docs/1.5/form/fields-list списочных полей w2ui] (id/text)

Пример:

<pre>
        $('main').w2grid ({ 
            searches: [
                {
                    field    : 'contract.id', 
                    caption  : 'Договор',
                    type     : 'enum',
                    options: {
                        url: '/_back/?type=plans&part=contracts',
                        compare: function () {return true},
                        onRequest: w2injectSearchValues,
                        onLoad: dia2w2uiDrop,
                        cacheMax: 1000,
                        filter: false,
                    }
                }, 
</pre>