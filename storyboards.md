>В каждом storyboard есть design(labels, images, background..) - его собственное оформление
### ENTER
***
- [ ] <b>LogInStoryBoard
- [x] <b>In progress by Ilya
- `Enter` 'login' 
- `Enter` 'Password'
- `Button` 'Log in' (-> проверка Enters-> (дернуть экран || -> QRScreenStoryBoard))
- `Button` 'Sign up' ( -> SignUpStoryBoard)

- [ ] <b>SignUpStoryBoard
- [x] <b>In process By Daria
- `Button` 'Back' (-> LogInStoryBoard)
- `Enter` 'login'
- `Enter` 'Password'
- `Enter` 'Password'
- `Button` 'Sign up' (-> (сервер: подтвердить e-mail) -> LogInStoryBoard)  работа с данными при рабочем серваке?

### SIDEMENU
***
- [ ] <b>MenuStoryBoard
- `SideMenu` 'Options'
  1. `SideMenuCell` 'FAQ' (-> FAQStoryBoard)
  2. `...continue`

##### SIDEMENU storyboards
***
- [ ] <b>FAQStoryBoard
- `Button` 'Back' (-> MenuStoryBoard)
- `Label` 'FAQ' (unactive)


### TABBAR
***
- [ ] <b>QRScreenStoryBoard
- `Image` 'MyQR' (unactive)
- `Label` 'Myid' (unactive)

- [ ] <b>MapScreenStoryBoard
- `...?` 'LocalCompaniesMap'

- [ ] <b>MyPlacesListScreenStoryBoard
- [x] <b>In progress by Ivan
- `TableView` 'MyPlacesList'
  1. `TableViewCell` 'Company' (-> CompanyStoryBoard)
  2. `...continue`


##### TABBAR storyboards
***
- [ ] <b>CompanyStoryBoard
- `Button` 'Back' (-> MyPlacesListScreenStoryBoard)
- `Label` 'CompanyName'(unactive)
- `Label` 'CompanyDescription'(unactive)
- `...?`  'CompanyMiniMap'(-> CompanyMapStoryBoard)

- [ ] <b>CompanyMapStoryBoard
- `Button` 'Back' (-> CompanyStoryBoard)
- `...?` 'CompanyMap'

