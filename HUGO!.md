### Необходимый софт

- [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Go](https://go.dev/doc/install) версии 1.18 и выше
- Scoop

`Выполнять в Powershell !Не под админом`
```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```
```
irm get.scoop.sh | iex
```
```
scoop install hugo-extended
```
- [hugo](https://github.com/gohugoio/hugo/releases/download/v0.110.0/hugo_extended_0.110.0_windows-amd64.zip) скачать и разархивировать

### Переменные среды

<details close>
<summary>Мой компьютер -> Свойства -> Дополнительные параметры системы -> Переменные среды...</summary>

***

**В ручную требуется добавить в path пользователя и path глобальный hugo который мы скачали и разархивировали**

![image](https://user-images.githubusercontent.com/125902714/221918420-3b5fcc40-9c59-449b-92f4-1a80cb983e1e.png)

![image](https://user-images.githubusercontent.com/125902714/221919126-03e251f2-c51c-4d7d-83ff-9a34210e898b.png)

![image](https://user-images.githubusercontent.com/125902714/221919299-fa651212-f589-4064-9d5c-3ba568e86aa2.png)

#### Проверка работоспособности

`Выполнять в git bash`

```
go version

hugo version
```
***
</details>

### Создание нового сайта

`Зайти в браузере на сайт [GitHub](https://github.com/) под своим пользователем`

- Создать новый репозиторий (обязательно public)

![image](https://user-images.githubusercontent.com/125902714/221926748-0db90b8a-f927-410d-a0de-55b834e9d891.png)

`Выполнять в git bash`

- Клонировать к себе проект ERP4FOOD в новую папку
```
git clone https://github.com/Konstanta-it-e4/documentation_storing.git
```
- Создание слепка сайта (используем новую папку в которой будет располагаться ваш сайт)
```
hugo new site <Ваше название>
```
- Переход в созданную директорию
```
cd <Ваше название>
```
- Создание нового репозитория .git
```
git init
```
- Фиксация данных
```
git add .
```
- Создание коммита
```
git commit -m "upload"
```
- Скопировать данные в созданную директорию из склонированного репозитория ERP4FOOD
<details close>
<summary>Копировать только то, что обведено</summary>

![image](https://user-images.githubusercontent.com/125902714/221925064-3265d0e7-8905-42a6-bf28-0bd74ad83980.png)

</details>

- Зайти в файл `config.toml` и заменить `baseURL` на путь созданного репозитория в GitHub

![image](https://user-images.githubusercontent.com/125902714/221929704-5469b362-5036-4df0-9757-8a6a60c87992.png)

- Фиксация данных
```
git add .
```
- Создание коммита
```
git commit -m "upload"
```
- Создания основной ветки репозитория
```
git branch -M main
```
- Привязка удаленного репозитория
```
git remote add origin <Ваш путь к репозиторию>
```
- Отправка данных в основную ветку
```
git push -u origin main
```
### Деплой

Переходим в браузере к созданному репозиторию `Settings > Actions > General > Workflow permissions` и переключаем на `Read and write permissions`

![image](https://user-images.githubusercontent.com/125902714/221976909-889c6ce7-89c0-43a3-893b-4f708bbeca7a.png)

Далее создаем страницу `Settings > Pages > Build and deployment > Source > GitHub Actions (Beta) > Hugo > Configure`

![image](https://user-images.githubusercontent.com/125902714/221977402-70620245-7e4a-436b-9521-1ec765fa1d7d.png)

В открывшемся окне ничего менять не надо, все настроено под наш генератор и репозиторий `Нажимаем Start commit`

![image](https://user-images.githubusercontent.com/125902714/221977990-ce2ea3a7-4838-4877-af2a-04e1d4f02fe7.png)

### Открытие сайта

Для перехода к сайту `Settings > Pages > Visit site`

![image](https://user-images.githubusercontent.com/125902714/221978609-66ece4fd-eb58-4f43-b449-46870573c201.png)

### Структура контента

#### Новая статья

Каждая статья находится в своей папке со своим названием и должна иметь один `_index.md`

![image](https://user-images.githubusercontent.com/125902714/221983061-848b9ae0-6b04-4644-97d0-cca9eebca0b5.png)

#### Название статьи для отображения

Статья имеет следующие параметры:

- title - Название статьи которое будет отображаться
- description - Описание объекта при наведении на него
- draft - Является ли черновиком (false/true)
- weight - Вес или нумерация статьи в общем списке

![image](https://user-images.githubusercontent.com/125902714/221983887-6c7c323f-2047-470d-bb5d-1fd7c9c3a3ad.png)

#### Изображения и другое медиа

Изображения и медиа должна находится в одной папке и на одном уровне с файлом `_index.md`

Синтаксис для ссылки на изображение:

[Имя_файла](Ссылка_на_файл)

![image](https://user-images.githubusercontent.com/125902714/221984263-499fc6f4-57f8-4033-8b8a-fba03b9e0a58.png)
