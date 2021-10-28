/**
 * String
 * Event
 * Array
 * 二次配列
 * For in JS
 * Arrow Function
 * Class ES6
 * JS DOM
 * classList
 * File API
 * Local storage
 * AJAX
 */

![](https://html.spec.whatwg.org/images/asyncdefer.svg)

## String
```
// 文字連結
str1 + str2;

// 置換
str.replace('対象文字','置換する文字');
// すべての対象文字「,」を置換する
elem.value = elem.value.replace(/,/g, '');

// 日時フォーマット変換用
function formatDate (date, format) 
{
    format = format.replace(/Y/g, date.getFullYear());
    format = format.replace(/m/g, ('0' + (date.getMonth() + 1)).slice(-2));
    format = format.replace(/d/g, ('0' + date.getDate()).slice(-2));
    format = format.replace(/H/g, ('0' + date.getHours()).slice(-2));
    format = format.replace(/i/g, ('0' + date.getMinutes()).slice(-2));
    format = format.replace(/s/g, ('0' + date.getSeconds()).slice(-2));
    return format;
}

// es6
let message = `${student.name} please see ${teacher.name} in ${teacher.room} to pick up your report card.`;
```

## Event
```
// getElementsByClassNameに対するaddEventListener
// 下記コードがエラーになった
document.getElementsByClassName( "jpg" ).addEventListener( "click", function(e) {...});
// forでloopの中で一つ一つaddEventListenerが必要となる
var jpgBtn = document.getElementsByClassName( "jpg" );
for (i = 0; i < jpgBtn.length; i++) {
    jpgBtn[i].addEventListener( "click", function(e) {
    console.log(this);
    console.log(e);
    });
}

// Submit
// フォームを送信する前に自動でJavaScript関数が実行され、その後にフォームを送信する処理に移行できます。
// onsubmitに"return false"の場合、submitしなくなる
<form onsubmit="任意のJavaScript関数"></form>
<form onsubmit="return validate()"></form>
// validate()のみの場合、onsubmit="true/false"だけだから、常にsubmit. returnしなければいけない
```

## Array
```
let fruits = ['Apple', 'Banana'];
let len = fruits.length; // 2
let last = fruits[fruits.length - 1]; // Banana
let newLength = fruits.push('Orange') // ["Apple", "Banana", "Orange"]
let last = fruits.pop() // remove Orange (from the end)
let first = fruits.shift() // remove Apple from the front
let newLength = fruits.unshift('Strawberry') // add to the front
fruits.push('Mango') // ["Strawberry", "Banana", "Mango"]

// Find the index of an item in the Array
let pos = fruits.indexOf('Banana') // 1 
let removedItem = fruits.splice(pos, 1) // ["Strawberry", "Mango"]

// 空配列かどうか
if(array.length) {

}

// objectのarray, あるkeyで検索
arr.find(x => x.id == 1) // [{id: 1, value: 'aaa'}, {id:2, value: 'bbb'}]なら　{id: 1, value: 'aaa'}

// get keys of 連想配列(object)
Object.keys(validationErrors)
```

## 二次配列
```
var orgSize = [];
orgSize[0]['width'] = 120;
// というふうにorgSizeを二次配列として使おうが、エラーになった。
orgSize[0] = {width:120};
// のように、さらに配列宣言をしないといけない。
```

## For in JS
```
// [For loop]
const digits = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
for (let i = 0; i < digits.length; i++) {
  console.log(digits[i]);
}

// [for...in loop]
const digits = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
for (const index in digits) {
  console.log(digits[index]);
}

// for...in loops loop over all enumerable properties, 
// this means if you add any additional properties to the array's prototype, 
// then those properties will also appear in the loop.
Array.prototype.decimalfy = function() {
  for (let i = 0; i < this.length; i++) {
    this[i] = this[i].toFixed(2);
  }
};

const digits = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
for (const index in digits) {
  console.log(digits[index]);
}

/* Prints:
0
1
2
3
4
5
6
7
8
9
function() {
 for (let i = 0; i < this.length; i++) {
  this[i] = this[i].toFixed(2);
 }
}
*/

// [for...of loop]
// The for...of loop will only loop over the values in the object. 
// for...in loopだとfunctionもloopの対象だが、for...of loopは対象外
const digits = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
for (const digit of digits) {
  console.log(digit);
}

// [forEach loop]
// forEach() is actually an array METHOD, so it can only be used exclusively with arrays. 
// There is also no way to stop or break a forEach loop.
// querySelectorAllの結果に対して適用できる
// Array.from()によって、Map/SetをArrayへ変換可能

const digits = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
digits.forEach(function(value){console.log(value)})

// callback functionに、引数３つ指定できる
array.forEach( function( value, index, array ) {

  // 繰り返し処理を書く

});
/* 
value：配列データの値
index：配列のインデックス番号
array：現在処理している配列
*/

// jquery each
$('input[type=file]').each(function(index, elem) {
  if (elem.files[0]) {
      // 1つでもファイルが選択された場合
      isFileSelected = true
      return false; // each loop抜ける
  }
})

// [Spread operator]
const fruits = ["apples", "bananas", "pears"];
const vegetables = ["corn", "potatoes", "carrots"];
// 2つArrayを結合
const produce = [...fruits, ...vegetables]; // ["apples", "bananas", "pears", "corn", "potatoes", "carrots"]
// 従来だと
const produce = fruits.concat(vegetables);

// その反対でも使える
const order = [20.17, 18.67, 1.50, "cheese", "eggs", "milk", "bread"];
const [total, subtotal, tax, ...items] = order;
console.log(total, subtotal, tax, items);  // 20.17 18.67 1.5 ["cheese", "eggs", "milk", "bread"]

// ...は引数の数が変わるfunctionで使える
sum(1, 2);
sum(10, 36, 7, 84, 90, 110);
sum(-23, 3000, 575000);

function sum(...nums) {
  let total = 0;
  for(const num of nums) {
    total += num;
  }
  return total;
}
```

## Arrow Function
```
const upperizedNames = ['Farrin', 'Kagure', 'Asser'].map(function(name) {
  return name.toUpperCase();
});

const upperizedNames = ['Farrin', 'Kagure', 'Asser'].map(
  name => name.toUpperCase()
);

// Regular functions can be either function declarations or function expressions, 
// however arrow functions are always expressions. 
// if there are two or more items in the parameter list, or if there are zero items in the list, then you need to wrap the list in parentheses:
const sayHi = () => console.log('Hello Udacity Student!');
sayHi();

const orderIceCream = (flavor, cone) => console.log(`Here's your ${flavor} ice cream in a ${cone} cone.`);
orderIceCream('chocolate', 'waffle');

// With regular functions, the value of this is set based on how the function is called. 
// With arrow functions, the value of this is based on the function's surrounding context. 
// In other words, the value of this inside an arrow function is the same as the value of this outside the function.
```

## Class ES6
```
// 従来の定義
var Car = function(loc) {
    var obj = Object.create(Car.methods);
    obj.loc = loc;
    return obj;
};

Car.methods = {
    move : function() {
        this.loc++;
    }
};

var car1 = Car(1);
car1.move();
var car2 = Car(9);
car2.move();

// https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Basics
// ES6は、classの中でconstructor functionとmethod一緒に定義できる
class Plane {
  constructor(numEngines) {
    this.numEngines = numEngines;
    this.enginesActive = false;
  }

  //staticをつけることで、static methodとして定義できる
  startEngines() { 
    console.log('starting engines…');
    this.enginesActive = true;
  }
}

typeof Plane; // function

// super must be called before this
// In a subclass constructor function, before this can be used, 
// a call to the super class must be made.

class Apple {}
class GrannySmith extends Apple {
  constructor(tartnessLevel, energy) {
    this.tartnessLevel = tartnessLevel; // `this` before `super` will throw an error!
    super(energy);
  }
}
```

## JS DOM
```
// get element, ElementはNodeの１種類
document.getElementById('footer');
document.getElementsByClassName('brand-color');
document.getElementsByTagName('p');

// querySelector
document.querySelector('#header');     // return one element
document.querySelectorAll('.header');  // return a list of elements, a NodeList
elem.querySelector('input[name="id"]') // name
// *=	部分一致; ^=	前方一致; $=	後方一致	;!=	否定

// style
elem.style.display = "none" // block...
$div.hide(); // jquery
$div.show();

// sets or returns the HTML content inside the selected element (i.e. between the tags) as string
elem.innerHTML  
// represents the HTML element itself, as well as its children.
elem.outerHTML
// just text content
elem.textContent
$(elem).text() // jquery
// get the visible text of the element. If CSS is used to hide any text inside that element, 
// innerText will not return that text, while textContent will return it. 
// innerText will also honor changes to things like capitalization.
elem.innerText

// createElement is a method on the document object
document.createElement('span'); 

// to use the .appendChild() method, it needs to be called on another element, NOT the document object!

.insertAdjacentHTML()
.removeChild()
.remove()

// might return whitespace (if there is any) to preserve the formatting of the underlying HTML source code.
.firstChild 
.firstElementChild
.parentElement

// delete mainHeading self
mainHeading.parentElement.removeChild(mainHeading); 
// same as above
mainHeading.remove();  

// only one
mainHeading.style.color = 'red'; 
mainHeading.style.cssText = 'color: blue; background-color: orange; font-size: 3.5em';
mainHeading.setAttribute('style', 'color: blue; background-color: orange; font-size: 3.5em;');

// returns a space-separated string of the classes
.className 
// returns a live DOMTokenList collection of the class attributes of the element. method付いている
.classList
```

## classList
```
const div = document.createElement('div');
div.className = 'foo';

// 最初の状態: <div class="foo"></div>
console.log(div.outerHTML);

// classList API を用いてクラスを除去、追加
div.classList.remove("foo");
div.classList.add("anotherclass");
```

## File API
```
// <input type="file" id="input" multiple>
// Accessing the first selected file
const selectedFile = document.getElementById('input').files[0];
selectedFile.name
selectedFile.size
selectedFile.type
```

## Local Storage
localStorage is similar to sessionStorage, except that while data stored in localStorage has no expiration time, 
data stored in sessionStorage gets cleared when the page session ends — that is, when the page is closed.

data stored by a script on a site accessed with HTTP (e.g., http://example.com) is put in a different localStorage object from the same site accessed with HTTPS (e.g., https://example.com).

The keys and the values are always in the UTF-16 DOMString format, which uses two bytes per character.
```
localStorage.setItem('myCat', 'Tom');
const cat = localStorage.getItem('myCat');
localStorage.removeItem('myCat');
localStorage.clear();
```

## AJAX
```
// ajaxSetupした内容をいったん無効化
$.ajaxSetup({
  headers: {
      'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
  }
});
delete $.ajaxSettings.headers["X-CSRF-TOKEN"]; 
doAjax();
$.ajaxSettings.headers["X-CSRF-TOKEN"] = $('meta[name="csrf-token"]').attr('content');


/**
 * file upload html(bootstarp)
 * file name表示
 * file type制限
 */

<div class="form-group">
    <label class="control-label">
        upload file
    </label>
    <div class="input-group">
        <input id="file-name" name="file-name" type="text" class="form-control" readonly="">
        <label class="input-group-btn">
            <span class="btn btn-primary">
                参照<input id="file" name="file" type="file" accept=".txt,.csv" style="display:none">
            </span>
        </label>
    </div>
</div>

<script>
    $('input[id=file]').change(function() {
        $('#file-name').val($(this).val().replace("C:\\fakepath\\", ""));
    });
</script>


/**
 * ajaxでform submit(upload fileあり)
 */

<script>
    formData = new FormData($('#formId').get(0));
    $.ajax({
        url: "{{ url('/api/endpoint') }}",
        method: 'POST',
        data: formData,
        processData: false, // fileある場合、必ずfalse
        contentType: false  // fileある場合、必ずfalse
    }).done(function(data, textStatus, jqXHR){
        //
    }).fail(function(jqXHR, textStatus, errorThrown){
        // laravel ajax Validationエラー
        if (jqXHR.status == 422) {
        }
    });
</script>

/**
 * ajax submit前にhtml5 validation
 */

// formはそのまま、jquery on('submit')使用すれば、html5 validationが効く
<script>
    $('#form').on('submit', function(e) {
        e.preventDefault();
        // $.ajax...
    })
</script>

/**
 * ajaxによる一覧から削除（確認modal起動）
 */

<script>
    $(function() {
        $('#table').on('click', '.js-delete', function(e) {
            id = e.currentTarget.dataset.id; // data-id事前設定
            document.getElementById('delete-form').action = "/admin/master/lists/" + id;
            $('#delete-modal').modal('show');
        });
    })
</script>

/**
 * 数字入力欄でカンマ区切り表示
 * 編集の場合カンマ非表示
 */

<script>
    // 数字入力欄にカンマ表示
    $('#app').on('blur', '.comma-separated-number', (e) => {
        elem = e.currentTarget;
        elem.value = Number(elem.value.replace(/,/g, '')).toLocaleString();
    });
    // 数字入力欄にカンマ非表示
    $('#app').on('focus', '.comma-separated-number', (e) => {
        elem = e.currentTarget;
        elem.value = elem.value.replace(/,/g, '');
    });
</script>
```