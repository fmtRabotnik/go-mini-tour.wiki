## Определение

**`byte`** - это тип данных, псевдоним для `uint8`.

* имеет ограничение от 0 до 255 в числовом диапазоне, так же как и `uint8`
* тип данных `byte` используется только для семантического различия между `uint8` и `byte`
* `byte` может представлять только символ ASCII, то есть 1 байт

## Объявление и присвоение
При объявление `byte` можно использовать прямые кавычки `''` или числовое значение от `0 - 255` и явно указать тип данных `byte`.
Значением по умолчанию для `byte` является `0` (uint8):
```go
var i byte = 's'
var j byte
var k byte = 120

fmt.Println(i) // 115
fmt.Println(j) // 0
fmt.Println(k) // 120

fmt.Printf("Size: %d\n", unsafe.Sizeof(i)) // 1
fmt.Printf("Size: %d\n", unsafe.Sizeof(j)) // 1
fmt.Printf("Size: %d\n", unsafe.Sizeof(k)) // 1 

fmt.Printf("Size: %s\n", reflect.TypeOf(i)) // uint8
fmt.Printf("Size: %s\n", reflect.TypeOf(j)) // uint8
fmt.Printf("Size: %s\n", reflect.TypeOf(k)) // uint8

fmt.Printf("Character: %c\n", i)  // s
fmt.Printf("Character: %c\n", j) //
fmt.Printf("Character: %c\n", k) // x
```
Если при об
При объявлении `byte` мы указываем тип, если этого не сделать,  по умолчанию присвоится тип `rune` 
```go
var b byte = 's' // явно указываем тип данных `byte`, чтобы не  получить `rune`
// так как 's' входит в кодировку ASCII, все работает отлично
// все символы ASCII занимают 1 байт и с ними можно работать при помощи `byte`
// использовать символ не входящий в ASCII невозможно, например многобайтовый символ 'л':
var s byte = 'л' // вызовет ошибку, 'л' - не входит в ASCII(0-255), надо использовать `rune`

fmt.Printf("Size: %d\n", unsafe.Sizeof(b))   // Size: 1
fmt.Printf("Type: %s\n", reflect.TypeOf(b))  // Type: uint8
fmt.Printf("Character: %c\n", b)             // Character: s
```
Теперь не укажем при присвоении тип данных:

