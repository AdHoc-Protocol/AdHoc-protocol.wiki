Предположим, необходимо построить систему обработку событий. В различных частях пользовательского исходного кода разбросаны обработчики событий - функции с определённой сигнатурой, помечены атрибутом макросом .
`#[event_handler]`

В дополнение к этому в пользовательском коде есть функции диспетчеризации событий, помеченные атрибутом 
`#[event_dispatcher]`
```Rust
#[event_dispatcher]
fn event1_dispatcher(src: &mut EventSource, event1: &Event1) {}

#[event_dispatcher]
fn event2_dispatcher(src: &mut EventSource, event: &Event2) {}

#[event_dispatcher]
fn event2_dispatcher2(src: &mut EventSource, event: &Event2) {}


#[event_handler]
fn handler2(src: &mut EventSource, event: &Event1) {}

#[event_handler]
fn handler3(src: &mut EventSource, event: &Event2) {}

#[event_handler]
fn handler4(src: &mut EventSource, event: &Event2) {}

#[event_handler]
fn handler5(src: &mut EventSource, event: &Event2) {}
```
После раскрытия всех макросов хотелось бы получить следущий исходный код
```Rust
fn event1_dispatcher(src: &mut EventSource, event1: &Event1) { handler2(src, event1); }

fn event2_dispatcher(src: &mut EventSource, event2: &Event2) {
    handler3(src, event2);
    handler4(src, event2);
    handler5(src, event2);
}

fn event2_dispatcher2(src: &mut EventSource, event2: &Event2) {
    handler3(src, event2);
    handler4(src, event2);
    handler5(src, event2);
}


fn handler2(src: &mut EventSource, event1: &Event1) {}

fn handler3(src: &mut EventSource, event2: &Event2) {}

fn handler4(src: &mut EventSource, event2: &Event2) {}

fn handler5(src: &mut EventSource, event2: &Event2) {}
```
Поскольку в Rust macros, по моим наблюдениям, момент вызова функции раскрытия макросов определяется его текстовым местоположением в исходном коде и в целом не предопределён. Создать подобное на текущий момент в Rust macros крайне затруднительно.

А в обсуждаемом случае необходимо гарантировать, что к моменту развертывания макросов `event_dispatcher` должна быть собрана информация обо всех функциях обработки событий, а это происходит в момент раскрытия макросов типа `event_handler`.

**Предлагаю**, добавив в описание макроса атрибут `expansion order`, дать возможность пользователям, при необходимости принудительно устанавливать очередность раскрытия некоторых макросов.

Макросы без атрибута очередности раскрытия раскрываются, как и прежде, сразу, в момент обнаружения. Раскрытие макросов с атрибутами откладывается до полного раскрытия всех макросов без атрибута очередности. 

В самом конце, обнаруженные макросы, с атрибутами очередности, сортируются по атрибуту очередности и вызываются последовательно согласно сортировки. 

