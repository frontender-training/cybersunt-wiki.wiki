# **Мобильное меню**

При условии, что сайт сделан по всем правилам доступности, открывает и закрывает меню одна и та же кнопка. По сути это переключатель, который убирает или добавляет для меню определенный класс. 

**Разметка документа по БЭМ**

```html
<button class="nav-toggle" type="button" aria-label="Переключатель открыть/закрыть меню"></button>

<nav class="main-nav" aria-label="Главное меню">
  <ul class="main-nav__list">
    <li class="main-nav__item">
      <a class="main-nav__link" href="#">Lorem 1</a>
    </li>
    ...
    <li class="main-nav__item">
       <a class="main-nav__link" href="#">Lorem ipsum N</a>
     </li>
   </ul>
</nav>
```
**Основные стили CSS для работы JS**
```css
.main-nav {
  display: none;
}

.main-nav--open {
  display: block;
}
```
**JavaScript**
```javascript
var navToggle = document.querySelector('.nav-toggle');

navToggle.addEventListener('click', function () {
  navToggle.classList.toggle('nav-toggle--open');
});
```
или же так, отделит обработчики от функций
```javascript
var navToggle = document.querySelector('.nav-toggle');

navToggle.addEventListener('click', switchMenu);

function switchMenu() {
  navToggle.classList.toggle('nav-toggle--open');
}
```
Так как кнопка сама по себе элемент интерактивный, то нам не нужно для нее дополнительно добавлять обработку событий с клавиатуры.

Предположим вместо **`button`** у нас прописан в разметке **`div`**. Тогда, в первую очередь, добавляем ему в разметку **`tabindex="0"`** и создаем обработчик события с клавиатуры. Переключение между режимами показа/скрытия меню осуществляется по нажатию на клавишу **`ENTER`**
```html
// HTML
<div class="nav-toggle" tabindex="0">
  <span></span>
</div>
```
```javascript
// JS 
var KEY_CODE_ENTER = 13;

function switchMenuEnterPress(evt) {
  if (evt.keyCode === KEY_CODE_ENTER) {
   navToggle.classList.toggle('nav-toggle--open');
  }  
}
```
А теперь все вместе
```javascript
//находим наш переключатель в разметке
var navToggle = document.querySelector('.nav-toggle');

// выносим в переменную код клавиши enter
var KEY_CODE_ENTER = 13;

// обработчик события по клику мыши
navToggle.addEventListener('click', switchMenu);

// обработчик события по нажатию на клавишу enter
navToggle.addEventListener('keydown', switchMenuEnterPress);

// функция скрытия/показа меню по клику мыши
function switchMenu() {
  navToggle.classList.toggle('nav-toggle--open');
}

// функция скрытия/показа меню по нажатию на клавишу enter
function switchMenuEnterPress(evt) {

  // проверяем действительно ли нажата клавиша enter
  if (evt.keyCode === KEY_CODE_ENTER) {
   navToggle.classList.toggle('nav-toggle--open');
  }  
}
```