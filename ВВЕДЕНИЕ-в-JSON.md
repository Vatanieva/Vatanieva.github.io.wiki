#  JSON
JSON (JavaScript Object Notation) – это формат передачи данных. Из названия видно, что формат основан на языке программирования JavaScript, однако он доступен и в других языках (Python, Ruby, PHP, Java).

JSON использует расширение .json. При использовании его в других файловых форматах (например, .html) строка JSON берётся в кавычки или присваивается переменной. Этот формат легко передаётся между веб-сервером и клиентом или браузером.

Легковесный и простой для восприятия JSON – отличная альтернатива XML.
JSON - это обычный текстовый файл, который имеет четкую структуру.
## Синтаксис и структура JSON 
Объект JSON имеет вид «ключ-значение» и обычно записывается в фигурных скобках. При работе с JSON все объекты хранятся в файле .json, но также они могут существовать как отдельные объекты в контексте программы.

## Объект JSON выглядит так:
{
"first_name" : "Shahnoz",
"last_name" : "Vatanieva",
"location" : "Khorog",
}

# Элементы JSON # 
* {....}- Словарь
        {
         "ключ":"значение",
         "ключ":"значение",
         "ключ":"значение",
         }

* [....]- Массив
         [
          "значение",
          "значение",
          "значение",
         ]

## JSON или XML? 
XML (eXtensible Markup Language) позволяет хранить данные в удобном для восприятия человека и машины виде. Формат XML поддерживается большим количеством языков программирования.

У XML и JSON очень много общего. Однако XML требует гораздо больше текста, следовательно, такие файлы объёмнее и их сложнее читать и писать. Более того, XML обрабатывается только с помощью интерпретатора XML, а JSON можно обработать с помощью простой функции. В отличие от JSON, XML не может хранить массивы.

## Сравнение два файла: они содержат одинаковые данные, но первый написан в формате XML, а второй в JSON.

###  users.xml 
![](https://github.com/Vatanieva/Vatanieva.github.io/blob/master/Picture1.png)
<users>
  <user>
  <username> John</username> <location>London</location>
  </user> 
  <user>
  <username>Jesse</username> <location>Washington</location>
  </user>
  <user>
  <username>Drew</username> <location>Paris</location>
  </user>
  <user>
  <username>Jamie</username> <location>Berlin</location>
  </user>
</users>

### users.json
![](https://github.com/Vatanieva/Vatanieva.github.io/blob/master/Picture2.png)
{"users": [

{"username" : "John", "location" : "London"},
{"username" : "Jesse", "location" : "Washington"},
{"username" : "Drew", "location" : "Paris"},
{"username" : "JamieMantisShrimp", "location" : "Berlin"}

] }

JSON – очень компактный формат, и он не требует такого количества тегов, как XML. Кроме того, XML, в отличие от JSON, не поддерживает массивы.