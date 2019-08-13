Данная функция
 
 function w2_popup_form () {
   return w2ui [$('.w2ui-popup .w2ui-form').attr ('name')]
 }

находит на экране форму ввода внутри текущего открытого popup-окна. Предназначена для упрощения кода обработчиков таких блоков UI:

 $_DO.update_unplanned_examinations_new_org = async function (e) {
  f = w2_popup_form ()	
  var v = f.values ()
  if (v.ordernumber == null) die ('ordernumber', 'Необходимо указать номер приказа')
  if (v.orderdate   == null) die ('orderdate',   'Необходимо указать дату приказа')
  //...
  f.lock ()	
  let data = await response ({type: 'planned_examinations', action: 'create'}, {data: v})
  w2_close_popup_reload_grid ()
  w2_confirm_open_tab ('Проверка создана. Открыть её страницу?', '/planned_examination/' + data.id)
 }
