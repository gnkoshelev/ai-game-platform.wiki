# ClassLoader
## Loader
* **LoadDotClass(url: URL, fullClassName: String): Class<*>?** Просто загружает fullClassName из файла, на который получит url.
```kotlin
val resource = javaClass.getResource("/Some.class")
val loader = Loader(arrayOf(resource.toURI().toURL()))
val loadedClass = loader.loadDotClass(resource, "full.path.to.Some")
val newInstance = loadedClass!!.newInstance()
```


* **_TODO_** _Загрузка удобней и без лишних проверок. С учетом особенностей компиляции Kt файлов и наших нужд_
* **_TODO_** _Загрузка из базы данных. (И в базу данных соотв. :)_
* **_TODO_** _Загрузка целых jar паков (для игр, например, или серьезных AI, которые неразумно писать в одном файле)_