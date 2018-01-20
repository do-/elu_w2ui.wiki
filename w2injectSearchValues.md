Функция, предназначенная для:

* назначения в качестве <code>onRequest</code>
* полю [http://w2ui.com/web/docs/1.5/form/fields-list списочного типа]
* на [http://w2ui.com/web/docs/1.5/w2grid.searches форме расширенного поиска]

в том случае, если требуется поставить его источник данных в зависимость от значений, введённых в поля выше.

Например, если задать

<pre>
            searches: [            
                {
                    field: 'id_plan',
                    caption: 'План', 
                    type: 'enum', 
                    options: {items: data.plans.items}
                },                                            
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

то по адресу '/_back/?type=plans&part=contracts' будут направляться AJAX-запросы, с JSON-телами, в корне каждого из которых будут присутствовать

<pre>
  "id_plan": [1, 5, ... 183 ...], // список id выбранных значений
  "id_plan__op": "in", // или "not_in" 
</pre>

Соответственно, на стороне сервера появляется возможность фильтровать множество договоров в зависимости от списка выбранных планов.