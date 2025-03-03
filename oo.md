package com.bober.profvecher.data

1# data class CategoryElements(
    val id: Int,
#2   val Image: Int,
    val title: String,
    val name: String,
    val prise: String,
)

data class CategoryList(
    val name: String
)

data class Image (val id: Int, val img: Int)

data class Objekt(
    var name: String
)

data class SignInDataObject(
    val email: String,
    val password: String
)

val Purple80 = Color(0xFFD0BCFF)
val PurpleGrey80 = Color(0xFFCCC2DC)
val Pink80 = Color(0xFFEFB8C8)

val Purple40 = Color(0xFF6650a4)
val PurpleGrey40 = Color(0xFF625b71)
val Pink40 = Color(0xFF7D5260)

val Red = Color(0xFFF87265)
val Accent = Color(0xFF48B2E7)
val SubTextDark = Color(0xFF707B81)
val Hint = Color(0xC66A6A6A)
val Textt = Color(0xFF2B2B2B)
val Block = Color(0xFFFFFFFF)
val Background = Color(0xFFF7F7F9)
val SubTextLight = Color(0xFFD8D8D8)
val Disable = Color(0xFF2B6B8B)
val Prozrach = Color(0x002B6B8B)

val HomeBack = Color(0xFFEFEFEF)

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun BockedSearchBarM3() {
    var query by remember { mutableStateOf("") }
    var active by remember { mutableStateOf(false) }

    var search = listOf("Ахлебиновка", "Арбуз", "Небо", "Солнце", "Буран", "Еблан")

    DockedSearchBar(
        query = query,
        onQueryChange = { query = it },
        onSearch = { newQuery ->
            println("Performing search on query: $newQuery")
        },
        active = active,
        onActiveChange = { active = it },
        modifier = Modifier.height(52.dp).fillMaxWidth(0.8f),
        placeholder = {
            Text(text = "Поиск", fontSize = 12.sp, color = Hint)
        },
        leadingIcon = {
            Icon(
                painter = painterResource(R.drawable.searchlupa) ,
                contentDescription = "Search"
            )
        },
        shape = RoundedCornerShape(14.dp),
        colors = SearchBarDefaults.colors(containerColor = Color.White),
        trailingIcon = {
            Row {
                if (active) {
                    IconButton(
                        onClick = {
                            if (query.isNotEmpty()) query = "" else active = false
                        }) {
                        Icon(
                            imageVector = Icons.Filled.Close,
                            contentDescription = "Close"
                        )
                    }
                }
            }
        }
    ) {
        search.takeLast(3).forEach { item ->
            ListItem(
                modifier = Modifier.clickable { query = item },
                headlineContent = { Text(text = item) },
                leadingContent = {
                    Icon(
                        painter = painterResource(R.drawable.baselinetime),
                        contentDescription = null
                    )
                }
            )
        }
    }
}

@Composable
fun ButtonMissPassword(
    text: String,
    onClick: () -> Unit,
) {
    val LoginFontFamily = FontFamily(
        Font(R.font.ralewaylight, FontWeight.Normal)
    )
    Button(
        onClick = onClick,
        modifier = Modifier
            .fillMaxWidth()
            .height(50.dp),

        shape = RoundedCornerShape(14.dp),
        colors = ButtonDefaults.buttonColors(
            containerColor = Accent
        )
    ) {
        Text(
            text = text,
            fontSize = 14.sp,
            fontStyle = FontStyle.Normal,
            fontWeight = FontWeight.Bold,
            color = Background,
            fontFamily = LoginFontFamily
        )
    }
}

@Composable
fun RoundedCorner(
    maxLines: Int = 1,
    singleLine: Boolean = true,
    text: String,
    label: String,
    onValueChange: (String) -> Unit,
) {
    val isPasswordVisible = remember { mutableStateOf(false) }

    TextField(
        value = text,
        onValueChange = { onValueChange(it) },
        shape = RoundedCornerShape(14.dp), // Изменяем скругление на 12.dp
        colors = TextFieldDefaults.colors(
            unfocusedContainerColor = Background,
            focusedContainerColor = SubTextLight,
            unfocusedIndicatorColor = Color.Transparent,
            focusedIndicatorColor = Color.Transparent
        ),
        modifier = Modifier.fillMaxWidth().height(52.dp),
        placeholder = {
            Text(text = label, fontSize = 14.sp, color = Hint) // Используем placeholder
        },
        singleLine = singleLine,
        maxLines = maxLines,
        textStyle = LocalTextStyle.current.copy(
            fontSize = 14.sp,
            color = Color.Black
        ),
        trailingIcon = {
            if (label == "••••••••") {
                IconButton(onClick = { isPasswordVisible.value = !isPasswordVisible.value }) {
                    Icon(
                        modifier = Modifier.size(20.dp),
                        painter = painterResource(id = if (isPasswordVisible.value) R.drawable.eye else R.drawable.closeeye),
                        contentDescription = "Показать пароль"
                    )
                }
            }
        },
        visualTransformation = if (isPasswordVisible.value && label == "••••••••") VisualTransformation.None else PasswordVisualTransformation()
    )
}

@Composable
fun SignIn(
    navController: NavController
) {
    val heFontFamily = FontFamily(
        Font(R.font.ralewaymedium, FontWeight.Normal)
    )
    val itFontFamily = FontFamily(
        Font(R.font.ralewaymediumitalic, FontWeight.Normal)
    )
    val raFontFamily = FontFamily(
        Font(R.font.ralewaymedium, FontWeight.Normal)
    )

    val errorState = remember {
        mutableStateOf("")
    }
    val emailState = remember {
        mutableStateOf("")
    }
    val passwordState = remember {
        mutableStateOf("")
    }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Block)
    ) {
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .padding(start = 20.dp, end = 20.dp),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center
        ) {
            Spacer(modifier = Modifier.height(150.dp))
            Row(
                verticalAlignment = Alignment.CenterVertically,
                horizontalArrangement = Arrangement.Center,
                modifier = Modifier
                    .fillMaxWidth()
            ) {
                Text(
                    text = "Привет",
                    color = Textt,
                    fontSize = 32.sp,
                    fontFamily = raFontFamily
                )
                Text(
                    text = "!",
                    color = Textt,
                    fontSize = 32.sp,
                    fontFamily = itFontFamily,
                )
            }
            Spacer(modifier = Modifier.height(10.dp))
            Text(
                text = "Заполните Свои Данные Или Продолжите Через Социальные Медиа",
                color = SubTextDark,
                fontSize = 16.sp,
                fontFamily = heFontFamily,
                textAlign = TextAlign.Center,
                modifier = Modifier
                    .fillMaxWidth(0.9f)
            )
            Spacer(modifier = Modifier.height(50.dp))
            Row(
                horizontalArrangement = Arrangement.Start,
                modifier = Modifier
                    .fillMaxWidth()
            ){
            Text(
                text = "Email",
                color = Textt,
                textAlign = TextAlign.End,
                fontSize = 16.sp
            )}
            Spacer(modifier = Modifier.height(10.dp))
            RoundedCornerPassword(
                text = emailState.value,
                label = "xyz@gmail.com",
            ) {
                emailState.value = it
            }
            Spacer(modifier = Modifier.height(20.dp))
            Row(
                horizontalArrangement = Arrangement.Start,
                modifier = Modifier
                    .fillMaxWidth()
            ){
            Text(
                text = "Пароль",
                color = Textt,
                fontSize = 16.sp,
                textAlign = TextAlign.Start
            )}
            Spacer(modifier = Modifier.height(10.dp))
            RoundedCorner(
                text = passwordState.value,
                label = "••••••••",
            ) {
                passwordState.value = it
            }
            Spacer(modifier = Modifier.height(10.dp))

            // Текст "Восстановить" выровнен по правому краю
            Box(
                modifier = Modifier.fillMaxWidth(),
                contentAlignment = Alignment.CenterEnd
            ) {
                Spacer(modifier = Modifier.height(15.dp))
                Text(
                    text = "Восстановить",
                    color = SubTextDark,
                    fontSize = 12.sp,
                    modifier = Modifier
                        .clickable { navController.navigate(Screen.ForgotPassword.route) }
                )
            }
            Spacer(modifier = Modifier.height(25.dp))

            LoginButton(
                text = "Войти",
                navController = navController
            )
            Row(
                verticalAlignment = Alignment.Bottom,
                horizontalArrangement = Arrangement.Center,
                modifier = Modifier
                    .fillMaxSize()
                    .padding(vertical = 50.dp),
            ) {
                Text(
                    text = "Вы впервые?",
                    color = Hint,
                    fontSize = 16.sp,
                )
                Text(
                    text = " Создать пользователя",
                    color = Textt,
                    fontSize = 16.sp,
                    modifier = Modifier
                        .clickable {
                            navController.navigate("registerAccount")
                        }
                )
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun Catalog(navController: NavController) {
    val categoryListElements = remember {
        mutableStateListOf(
            CategoryElements(
                1,
                R.drawable.minikorzinka,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                2,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                3,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                4,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                5,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
        )
    }
    Scaffold(
        topBar = {
            TopAppBar(
                title = {},
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Color(android.graphics.Color.parseColor("#EFEFEF")),
                ),
                modifier = Modifier,
                actions = {
                    Row(
                        modifier = Modifier.fillMaxWidth(),
                        horizontalArrangement = Arrangement.SpaceBetween,
                        verticalAlignment = Alignment.CenterVertically
                    ) {
                        Box(
                            modifier = Modifier
                                .padding(10.dp)
                                .size(40.dp)
                                .background(
                                    Color.White,
                                    shape = CircleShape
                                )

                        ) {
                            IconButton(onClick = {
                                navController.navigate(Screen.Home.route)
                            }) {
                                Icon(
                                    imageVector = Icons.Default.KeyboardArrowLeft,
                                    contentDescription = "",
                                    tint = Color.Black
                                )
                            }
                        }
                        Text(
                            text = "Популярное",
                            fontSize = 17.sp,
                            color = Color.Black,
                            textAlign = TextAlign.Center
                        )
                        Box(
                            modifier = Modifier
                                .padding(10.dp)
                                .size(40.dp)
                                .background(
                                    Color.White,
                                    shape = CircleShape
                                )

                        ) {
                            IconButton(onClick = {}) {
                                Icon(
                                    imageVector = Icons.Default.FavoriteBorder,
                                    contentDescription = "",
                                    tint = Color.Black
                                )
                            }
                        }

                    }
                }
            )
        }
    ) { paddingValues ->
        ProductGrid(
            products = categoryListElements,
            paddingValues = paddingValues,
            onProductClick = { product ->
                navController.navigate("product_details/${product.id}")
            },
            onFavoriteClick = { product ->
                // Добавление в избранное
            },
            onAddToCartClick = { product ->
                // Добавление в корзину
            }
        )
    }
}

@Composable
private fun ProductGrid(
    products: List<CategoryElements>,
    paddingValues: PaddingValues,
    onProductClick: (CategoryElements) -> Unit,
    onFavoriteClick: (CategoryElements) -> Unit,
    onAddToCartClick: (CategoryElements) -> Unit
) {
    LazyVerticalGrid(
        columns = GridCells.Fixed(2),
        contentPadding = PaddingValues(16.dp),
        horizontalArrangement = Arrangement.spacedBy(8.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp),
        modifier = Modifier
            .fillMaxSize()
            .padding(paddingValues)
            .background(Color(android.graphics.Color.parseColor("#EFEFEF")))
    ) {
        items(products) { product ->
            ProductCard(
                product = product,
                onProductClick = { onProductClick(product) },
                onFavoriteClick = { onFavoriteClick(product) },
                onAddToCartClick = { onAddToCartClick(product) }
            )
        }
    }
}

@Composable
private fun ProductCard(
    product: CategoryElements,
    onProductClick: () -> Unit,
    onFavoriteClick: () -> Unit,
    onAddToCartClick: () -> Unit
) {
    Card(
        elevation = CardDefaults.cardElevation(defaultElevation = 10.dp),
        colors = CardDefaults.cardColors(containerColor = Color.White),
        modifier = Modifier
            .padding(5.dp)
            .width(170.dp)
            .clickable(onClick = onProductClick),
        shape = RoundedCornerShape(15.dp)
    ) {
        Column {
            Box(modifier = Modifier.fillMaxWidth()) {
                IconButton(
                    onClick = onFavoriteClick,
                    modifier = Modifier.align(Alignment.TopEnd)
                ) {
                    Image(
                        painter = painterResource(id = R.drawable.heart),
                        contentDescription = "Добавить в избранное",
                        modifier = Modifier.size(15.dp)
                    )
                }
            }

            Image(
                painter = painterResource(id = product.Image),
                contentDescription = product.name,
                modifier = Modifier
                    .size(120.dp)
                    .padding(horizontal = 8.dp)
                    .align(Alignment.CenterHorizontally),
                contentScale = ContentScale.Fit
            )

            Column(
                modifier = Modifier.padding(horizontal = 8.dp, vertical = 4.dp)
            ) {
                Text(
                    text = product.title,
                    modifier = Modifier.padding(vertical = 2.dp),
                    fontSize = 16.sp,
                    color = Color.Gray
                )

                Text(
                    text = product.name,
                    modifier = Modifier.padding(vertical = 2.dp),
                    fontSize = 18.sp,
                    color = Color.Black,
                    fontWeight = FontWeight.Medium
                )

                Row(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(top = 4.dp),
                    horizontalArrangement = Arrangement.SpaceBetween,
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Text(
                        text = product.prise,
                        fontSize = 18.sp,
                        color = Color.Black,
                        fontWeight = FontWeight.Bold
                    )

                    IconButton(
                        onClick = onAddToCartClick,
                        modifier = Modifier
                            .size(40.dp)
                            .background(
                                Color(android.graphics.Color.parseColor("#03A9F4")),
                                RoundedCornerShape(topStart = 16.dp, bottomEnd = 16.dp)
                            )
                    ) {
                        Image(
                            painter = painterResource(id = R.drawable.telega),
                            contentDescription = "Добавить в корзину",
                            modifier = Modifier.size(14.dp)
                        )
                    }
                }
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun Home(navController: NavController) {

    val categoryList = remember {
        mutableStateListOf(
            CategoryList("Все"),
            CategoryList("Outdoor"),
            CategoryList("Tennis"),
            CategoryList("Running")
        )
    }
    val categoryListElements = remember {
        mutableStateListOf(
            CategoryElements(
                1,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                2,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                3,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                4,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                5,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
        )
    }
    var text by remember { mutableStateOf(TextFieldValue("")) }
    var text2 by remember { mutableStateOf(TextFieldValue("")) }

    Scaffold(
        containerColor = HomeBack,
        contentColor = HomeBack,
        modifier = Modifier.systemBarsPadding(),
        bottomBar = { BottomNavigationBarWithBackground(navController) },
        topBar = {
            TopAppBar(
                title = {},  // Очищаем стандартный title
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = HomeBack,
                ),
                modifier = Modifier.fillMaxWidth(0.95f),
                actions = {
                    Row(
                        modifier = Modifier
                            .fillMaxWidth(0.95f),
                        horizontalArrangement = Arrangement.SpaceBetween,
                        verticalAlignment = Alignment.CenterVertically
                    ) {
                        Image(
                            painter = painterResource(id = R.drawable.hamburger),
                            contentDescription = "",
                            modifier = Modifier.align(Alignment.CenterVertically)
                        )

                        Box(
                            modifier = Modifier
                                .weight(1f)
                                .padding(horizontal = 16.dp),
                            contentAlignment = Alignment.Center
                        ) {
                            Text(
                                text = "Главная",
                                fontSize = 32.sp,
                                textAlign = TextAlign.Center,
                                modifier = Modifier.align(Alignment.Center)
                            )

                            Image(
                                painter = painterResource(id = R.drawable.tripoloskivlevovverx),
                                contentDescription = "",
                                modifier = Modifier
                                    .align(Alignment.Center)
                                    .offset(x = (-66).dp, y = (-16).dp)
                            )
                        }
                        BadgedBox(
                            modifier = Modifier.align(Alignment.CenterVertically),
                            badge = {
                                Badge(modifier = Modifier.size(8.dp), containerColor = Red) { }
                            }
                        ) {
                            Box(
                                modifier = Modifier
                                    .size(44.dp)
                                    .background(Block, CircleShape)
                            ) {
                                Image(
                                    painter = painterResource(id = R.drawable.bag2),
                                    contentDescription = "",
                                    modifier = Modifier
                                        .size(24.dp)
                                        .align(Alignment.Center)
                                )
                            }
                        }
                    }
                }
            )
        }
    ) { paddingValues ->
        Box(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
        ) {
            LazyColumn(  // Заменяем внешний Column на LazyColumn
                modifier = Modifier
                    .fillMaxSize()
                    .background(HomeBack)
            ) {
                item {

                    Row(
                        horizontalArrangement = Arrangement.SpaceBetween,
                        verticalAlignment = Alignment.CenterVertically
                    ) {
                        TextField(
                            modifier = Modifier
                                .width(280.dp)
                                .padding(10.dp),
                            value = text,
                            maxLines = 1,
                            shape = RoundedCornerShape(20.dp),
                            colors = TextFieldDefaults.colors(
                                focusedContainerColor = Color.White, // Цвет фона текстового поля, когда оно в фокусе
                                unfocusedContainerColor = Color.White, // Цвет фона текстового поля, когда оно не в фокусе
                                disabledContainerColor = Color.White, // Цвет фона текстового поля, когда оно отключено (disabled)
                                focusedIndicatorColor = Color.Transparent, // Цвет рамки (индикатора) текстового поля, когда оно в фокусе
                                unfocusedIndicatorColor = Color.Transparent, // Цвет рамки (индикатора) текстового поля, когда оно не в фокусе
                                focusedLabelColor = Color.Gray, // Цвет метки (label), когда текстовое поле в фокусе
                                unfocusedLabelColor = Color.Gray, // Цвет метки (label), когда текстовое поле не в фокусе
                                focusedTextColor = Color.Black,//цвет когда вводится текст и он в фокусе
                                unfocusedTextColor = Color.Black//цвет когда вводится текст и он в не в фокусе
                            ),


                            leadingIcon = {
                                Icon(
                                    imageVector = Icons.Default.Search,
                                    contentDescription = "",
                                    tint = Color.Black,
                                    modifier = Modifier.clickable {
                                        navController.navigate("POISK")
                                    }

                                )
                            },
                            onValueChange = {
                                text = it
                            },
                            label = {
                                Text(
                                    text = "Поиск",
                                    color = Color.Gray
                                )
                            },
                        )
                        IconButton(modifier = Modifier.size(100.dp),
                            onClick = {
                            }) {
                            Image(
                                painter = painterResource(id = R.drawable.poloskinasiniyfon),
                                contentDescription = "",
                                modifier = Modifier
                                    .size(100.dp)
                                    .padding(end = 10.dp)
                            )
                        }
                    }
                }
                item {
                    Column {
                        Text(
                            text = "Категории",
                            fontSize = 17.sp,
                            color = Color.Black,
                            modifier = Modifier.padding(8.dp)
                        )
                        LazyRow(
                            contentPadding = PaddingValues(//Параметр contentPadding задает отступы вокруг содержимого LazyRow.
                                horizontal = 6.dp,//между краями элемента и установленным контентом будет по 16dp
                                vertical = 8.dp
                            ),
                            horizontalArrangement = Arrangement.spacedBy(4.dp),

                            ) {
                            items(categoryList.size) { index ->
                                ListRow(
                                    model = categoryList[index],
                                    navController = navController  // Передаем navController
                                )
                            }
                        }
                    }
                }
                item {
                    Row(
                        modifier = Modifier.fillMaxWidth(),
                        horizontalArrangement = Arrangement.SpaceBetween
                    ) {
                        Text(
                            text = "Популярное",
                            fontSize = 17.sp,
                            color = Color.Black,
                            modifier = Modifier.padding(8.dp)
                        )
                        Box(
                            modifier = Modifier
                                .clickable {
                                    navController.navigate("POPULAR")
                                }
                                .padding(8.dp)
                        ) {
                            Text(
                                text = "Все",
                                fontSize = 17.sp,
                                color = Color(0xFF03A9F4)
                            )
                        }

                    }
                }
                item {
                    LazyRow(
                        contentPadding = PaddingValues(//Параметр contentPadding задает отступы вокруг содержимого LazyRow.
                            horizontal = 6.dp,//между краями элемента и установленным контентом будет по 16dp
                            vertical = 8.dp
                        ),
                        horizontalArrangement = Arrangement.spacedBy(4.dp),

                        ) {
                        items(categoryListElements.size) { index ->
                            ListRowCat(
                                model = categoryListElements[index],
                                navController = navController
                            )
                        }
                    }
                }
                item {
                    Row(
                        modifier = Modifier.fillMaxWidth(),
                        horizontalArrangement = Arrangement.SpaceBetween
                    ) {
                        Text(
                            text = "Акции",
                            fontSize = 17.sp,
                            color = Color.Black,
                            modifier = Modifier.padding(8.dp)
                        )

                        Box(
                            modifier = Modifier
                                .clickable {

                                }
                                .padding(8.dp)
                        ) {
                            Text(
                                text = "Все",
                                fontSize = 17.sp,
                                color = Color(0xFF03A9F4)
                            )
                        }
                    }
                }
                item {
                    Column(  // Добавляем Column для возможности выравнивания
                        horizontalAlignment = Alignment.CenterHorizontally,
                        verticalArrangement = Arrangement.Center// Центрируем содержимое по горизонтали
                    ) {
                        Box(modifier = Modifier.fillMaxSize()) {
                            Image(
                                painter = painterResource(id = R.drawable.summersalefifteenprocent),
                                contentDescription = "",
                                modifier = Modifier
                                    .size(300.dp)
                                    .padding(start = 8.dp)
                            )
                        }


                    }
                }
            }

        }
    }
}

@Composable
fun BottomNavigationBarWithBackground(navController: NavController) {
    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(80.dp)
            .background(Color.Red)
            .navigationBarsPadding()
    ) {
        // Фоновое изображение
        Image(
            painter = painterResource(id = R.drawable.bottomnavigationbar),
            contentDescription = "Navigation background",
            modifier = Modifier
                .fillMaxSize(),
            contentScale = ContentScale.FillBounds,
            colorFilter = ColorFilter.tint(color = Color.White)
        )

        // Получаем текущий маршрут
        val currentRoute = navController.currentBackStackEntryAsState().value?.destination?.route

        // Навигационные элементы
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .align(Alignment.Center),
            horizontalArrangement = Arrangement.SpaceEvenly,
            verticalAlignment = Alignment.CenterVertically
        ) {
            NavigationItem(
                icon = R.drawable.home_2,
                contentDescription = "Home",
                isSelected = currentRoute == "home",
                onClick = { navController.navigate("HOME") }
            )
            NavigationItem(
                icon = R.drawable.heart,
                contentDescription = "Favorites",
                isSelected = currentRoute == "favorites",
                onClick = { navController.navigate("FAVORITE") }
            )
            Box(
                modifier = Modifier
                    .padding(10.dp)
                    .size(40.dp)
                    .background(
                        Color(android.graphics.Color.parseColor("#03A9F4")),
                        shape = CircleShape
                    )

            ) {
                NavigationItem(
                    icon = R.drawable.bag2,
                    contentDescription = "Cart",
                    isSelected = currentRoute == "cart",
                    onClick = { navController.navigate("BASKET") }
                )
            }
            NavigationItem(
                icon = R.drawable.notification,
                contentDescription = "Notifications",
                isSelected = currentRoute == "notifications",
                onClick = { navController.navigate("NOTIFICATIONS") }
            )
            NavigationItem(
                icon = R.drawable.person,
                contentDescription = "Profile",
                isSelected = currentRoute == "profile",
                onClick = { navController.navigate("PROFILE") }
            )
        }
    }
}

@Composable
fun NavigationItem(
    icon: Int,
    contentDescription: String,
    isSelected: Boolean = false,
    onClick: () -> Unit,
) {
    Box(
        modifier = Modifier
            .size(48.dp)
            .then(
                if (isSelected) {
                    Modifier
                        .background(
                            color = Color(0xFF40BFFF),
                            shape = CircleShape
                        )
                        .shadow(
                            elevation = 8.dp,
                            shape = CircleShape,
                        )
                } else {
                    Modifier
                }
            ),
        contentAlignment = Alignment.Center
    ) {
        IconButton(
            onClick = onClick,
            modifier = Modifier.size(48.dp)
        ) {
            Image(
                painter = painterResource(id = icon),
                contentDescription = contentDescription,
                modifier = Modifier.size(24.dp),
                colorFilter = if (isSelected) {
                    ColorFilter.tint(Color.White)
                } else {
                    ColorFilter.tint(Color(0xFF9098B1))
                }
            )
        }
    }
}

@Composable
fun ListRow(
    model: CategoryList,
    modifier: Modifier = Modifier,
    navController: NavController,
) {
    Row(//Горизонтальный контейнер для элементов
        verticalAlignment = Alignment.CenterVertically,

        modifier = Modifier
            .wrapContentHeight()
            .fillMaxWidth()
    ) {
        Card(
            elevation = CardDefaults.cardElevation(defaultElevation = 10.dp),
            colors = CardDefaults.cardColors(
                containerColor = Color.White
            ),
            modifier = Modifier
                .padding(5.dp)
                .clickable {
                    navController.navigate("CATEGORY")
                }
        ) {
            Text(//Отображает название
                text = model.name,
                modifier = Modifier.padding(8.dp),
                fontSize = 18.sp,
                color = Color.Black
            )

        }


    }

}

@Composable
fun ListRowCat(
    model: CategoryElements,
    modifier: Modifier = Modifier,
    navController: NavController,

    ) {
    var isFavorite by remember { mutableStateOf(false) }
    Row(//Горизонтальный контейнер для элементов
        verticalAlignment = Alignment.CenterVertically,

        modifier = Modifier
            .wrapContentHeight()
            .fillMaxWidth()
    ) {
        Card(
            elevation = CardDefaults.cardElevation(defaultElevation = 10.dp),
            colors = CardDefaults.cardColors(
                containerColor = Color.White
            ),
            modifier = Modifier
                .padding(5.dp)
                .width(170.dp)
                .clickable {
                    // Переход в класс FAVORITE при нажатии на карточку
                    navController.navigate(Screen.Details.route)
                },
            shape = RoundedCornerShape(15.dp), // Устанавливаем ширину карточки в 200dp
        ) {
            IconButton(
                onClick = {
                    isFavorite = !isFavorite  // Меняем состояние при клике
                    if (isFavorite) {
                        navController.navigate(Screen.Favorite.route)
                    }
                }
            ) {
                Image(
                    painter = painterResource(
                        id = if (isFavorite) {
                            R.drawable.heartzapoln  // Заполненное сердце
                        } else {
                            R.drawable.heart  // Пустое сердце
                        }
                    ),
                    contentDescription = "favorite",
                    modifier = Modifier.size(15.dp),
                )
            }
            Image(
                painter = painterResource(id = model.Image),
                contentDescription = "",
                modifier = Modifier
                    .size(120.dp)
                    .padding(start = 8.dp)
                    .align(Alignment.CenterHorizontally)
            )
            Text(//Отображает название
                text = model.title,
                modifier = Modifier.padding(5.dp),
                fontSize = 18.sp,
                color = Color.Black
            )
            Text(
                text = model.name,
                modifier = Modifier.padding(5.dp),
                fontSize = 18.sp,
                color = Color.Black
            )
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween
            ) {
                Text(
                    text = model.prise,
                    modifier = Modifier.padding(5.dp),
                    fontSize = 18.sp,
                    color = Color.Black
                )
                Box(
                    modifier = Modifier
                        .size(40.dp) // Размер контейнера
                        .background(
                            Color(android.graphics.Color.parseColor("#03A9F4")),
                            shape = RoundedCornerShape(topStart = 16.dp, bottomEnd = 16.dp)
                        ) // Круглый фон
                        .padding(8.dp), // Отступы внутри
                    contentAlignment = Alignment.Center // Центрируем содержимое
                ) {
                    IconButton(onClick = { /* Действие при нажатии */ }) {
                        Image(
                            painter = painterResource(id = R.drawable.telega),
                            contentDescription = "",
                            modifier = Modifier.size(14.dp),

                            )
                    }
                }

            }
        }


    }

}

@Composable
fun ListRowActia() {
    Card(
        elevation = CardDefaults.cardElevation(defaultElevation = 10.dp),
        colors = CardDefaults.cardColors(
            containerColor = Color.White
        ),
        modifier = Modifier
            .padding(5.dp)
            .width(170.dp),
        shape = RoundedCornerShape(15.dp)
    ) {
        Column(  // Добавляем Column для возможности выравнивания
            horizontalAlignment = Alignment.CenterHorizontally  // Центрируем содержимое по горизонтали
        ) {
            Image(
                painter = painterResource(id = R.drawable.summersalefifteenprocent),
                contentDescription = "",
                modifier = Modifier
                    .size(120.dp)
                    .padding(start = 8.dp)
            )
        }
    }
}

@Composable
fun NavigationBar(navController: NavController) {
    var index by remember { mutableStateOf(0) }
    androidx.compose.material3.NavigationBar(
        containerColor = Color.White
    ) {
        NavigationBarItem(
            icon = {
                IconButton(onClick = { /* Действие при нажатии */ }) {
                    Image(
                        painter = painterResource(id = R.drawable.home_2),
                        contentDescription = "home",
                        modifier = Modifier.size(20.dp)
                    )
                }
            },
            label = {
                Text(
                    text = ""
                )
            },
            selected = index == 0,
            onClick = { index == 0 },
            colors = NavigationBarItemDefaults.colors(
                selectedIconColor = Color.White,
                unselectedIconColor = Color.White.copy(alpha = 0.5f),
                selectedTextColor = Color.White,
                unselectedTextColor = Color.White.copy(alpha = 0.5f),
                indicatorColor = Color(android.graphics.Color.parseColor("#D9D9D9"))
            )
        )
        NavigationBarItem(
            icon = {
                IconButton(onClick = { /* Действие при нажатии */ }) {
                    Image(
                        painter = painterResource(id = R.drawable.heart),
                        contentDescription = "home",
                        modifier = Modifier.size(20.dp)
                    )
                }
            },
            label = {
                Text(
                    text = ""
                )
            },
            selected = index == 1,
            onClick = { index == 1 },
            colors = NavigationBarItemDefaults.colors(
                selectedIconColor = Color.White,
                unselectedIconColor = Color.White.copy(alpha = 0.5f),
                selectedTextColor = Color.White,
                unselectedTextColor = Color.White.copy(alpha = 0.5f),
                indicatorColor = Color(android.graphics.Color.parseColor("#B4B3B3"))
            )
        )

        NavigationBarItem(
            icon = {
                Box(
                    modifier = Modifier
                        .size(50.dp) // Размер контейнера
                        .background(
                            Color(android.graphics.Color.parseColor("#03A9F4")),
                            shape = CircleShape
                        ) // Круглый фон
                        .padding(8.dp), // Отступы внутри
                    contentAlignment = Alignment.Center // Центрируем содержимое
                ) {
                    IconButton(onClick = { /* Действие при нажатии */ }) {
                        Image(
                            painter = painterResource(id = R.drawable.bag2),
                            contentDescription = "home",
                            modifier = Modifier.size(20.dp)
                        )
                    }
                }
            },
            label = {
                Text(
                    text = ""
                )
            },
            selected = index == 1,
            onClick = { /* Обработчик клика */ },
            colors = NavigationBarItemDefaults.colors(
                selectedIconColor = Color.White,
                unselectedIconColor = Color.White.copy(alpha = 0.5f),
                selectedTextColor = Color.White,
                unselectedTextColor = Color.White.copy(alpha = 0.5f),
                indicatorColor = Color.Transparent // Используйте прозрачный цвет, если не нужен индикатор
            )
        )

        NavigationBarItem(
            icon = {
                IconButton(onClick = { /* Действие при нажатии */ }) {
                    Image(
                        painter = painterResource(id = R.drawable.notification),
                        contentDescription = "home",
                        modifier = Modifier.size(20.dp)
                    )
                }
            },
            label = {
                Text(
                    text = ""
                )
            },
            selected = index == 1,
            onClick = { index == 1 },
            colors = NavigationBarItemDefaults.colors(
                selectedIconColor = Color.White,
                unselectedIconColor = Color.White.copy(alpha = 0.5f),
                selectedTextColor = Color.White,
                unselectedTextColor = Color.White.copy(alpha = 0.5f),
                indicatorColor = Color(android.graphics.Color.parseColor("#B4B3B3"))
            )
        )
        NavigationBarItem(
            icon = {
                IconButton(onClick = { /* Действие при нажатии */ }) {
                    Image(
                        painter = painterResource(id = R.drawable.person),
                        contentDescription = "home",
                        modifier = Modifier.size(20.dp)
                    )
                }
            },
            label = {
                Text(
                    text = ""
                )
            },
            selected = index == 1,
            onClick = { index == 1 },
            colors = NavigationBarItemDefaults.colors(
                selectedIconColor = Color.White,
                unselectedIconColor = Color.White.copy(alpha = 0.5f),
                selectedTextColor = Color.White,
                unselectedTextColor = Color.White.copy(alpha = 0.5f),
                indicatorColor = Color(android.graphics.Color.parseColor("#B4B3B3"))
            )
        )
    }
}

data class Slide(
    val image: Int,
    val title1: String,
    val title2: String,
    val title3: String,
    val buttonText: String,
)

@Composable
fun Onboard(navController: NavController) {
    val gradient = Brush.linearGradient(
        colors = listOf(
            Color(71, 176, 229, 255),
            Color(67, 166, 216, 255),
            Color(63, 156, 203, 255),
            Color(59, 146, 190, 255),
            Color(56, 138, 179, 255),
            Color(51, 126, 164, 255),
            Color(47, 116, 151, 255),
            Color(43, 107, 139, 255)
        )
    )

    val slides = listOf(
        Slide(
            image = R.drawable.legkros,
            title1 = "ДОБРО",
            title2 = "ПОЖАЛОВАТЬ",
            title3 = "",
            buttonText = "Начать"
        ),
        Slide(
            image = R.drawable.krostwo,
            title1 = "Начнем",
            title2 = "путешествие",
            title3 = "Умная, великолепная и модная\nколлекция Изучите сейчас",
            buttonText = "Далее"
        ),
        Slide(
            image = R.drawable.jordan,
            title1 = "У вас есть сила, ",
            title2 = "чтобы",
            title3 = "В вашей комнате много красивых и привлекательных растений",
            buttonText = "Далее"
        )
    )

    var currentSlideIndex by remember { mutableStateOf(0) }
    var offsetX by remember { mutableStateOf(0f) }
    val coroutineScope = rememberCoroutineScope()

    Surface(modifier = Modifier.fillMaxSize()) {
        Column(
            verticalArrangement = Arrangement.Top,
            horizontalAlignment = Alignment.CenterHorizontally,
            modifier = Modifier
                .background(gradient)
                .padding(top = 40.dp)
                .pointerInput(Unit) {
                    detectHorizontalDragGestures(
                        onDragStart = { },
                        onDragEnd = {
                            coroutineScope.launch {
                                val targetIndex = when {
                                    offsetX < -size.width / 3 && currentSlideIndex < slides.size - 1 -> currentSlideIndex + 1
                                    offsetX > size.width / 3 && currentSlideIndex > 0 -> currentSlideIndex - 1
                                    else -> currentSlideIndex
                                }

                                if (targetIndex != currentSlideIndex) {
                                    currentSlideIndex = targetIndex
                                }

                                animate(
                                    initialValue = offsetX,
                                    targetValue = 0f,
                                    animationSpec = spring(
                                        dampingRatio = 0.8f,
                                        stiffness = 400f
                                    )
                                ) { value, _ ->
                                    offsetX = value
                                }
                            }
                        },
                        onDragCancel = {
                            coroutineScope.launch {
                                animate(
                                    initialValue = offsetX,
                                    targetValue = 0f,
                                    animationSpec = spring()
                                ) { value, _ ->
                                    offsetX = value
                                }
                            }
                        }
                    ) { change, dragAmount ->
                        change.consume()
                        offsetX = (offsetX + dragAmount).coerceIn(
                            -size.width.toFloat(),
                            size.width.toFloat()
                        )
                    }
                }
        ) {
            Box(
                modifier = Modifier
                    .fillMaxWidth()
                    .offset(x = offsetX.dp)
            ) {
                Column(
                    horizontalAlignment = Alignment.CenterHorizontally,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    if (currentSlideIndex == 0) {
                        Text(
                            text = slides[currentSlideIndex].title1,
                            fontSize = 34.sp,
                            color = Block,
                            textAlign = TextAlign.Center,
                            modifier = Modifier.padding(top = 48.dp)
                        )
                        Text(
                            text = slides[currentSlideIndex].title2,
                            fontSize = 34.sp,
                            color = Block,
                            textAlign = TextAlign.Center,
                        )
                        Text(
                            text = slides[currentSlideIndex].title3,
                            fontSize = 16.sp,
                            color = SubTextLight,
                            textAlign = TextAlign.Center,
                            modifier = Modifier.padding(8.dp)
                        )
                    }
                    if (currentSlideIndex == 0) {
                        Spacer(modifier = Modifier.height(50.dp))
                        Image(
                            painter = painterResource(id = slides[currentSlideIndex].image),
                            contentDescription = null,
                            modifier = Modifier
                                .fillMaxWidth()
                                .height(if (currentSlideIndex == 0) 375.dp else 302.dp) // Высота зависит от слайда
                                .padding(top = if (currentSlideIndex == 0) 16.dp else 0.dp)
                        )
                    }
                    if (currentSlideIndex != 0) {
                        Spacer(modifier = Modifier.height(60.dp))
                        Box(
                            modifier = Modifier.fillMaxWidth()
                        ) {
                            Image(
                                painter = painterResource(id = slides[currentSlideIndex].image),
                                contentDescription = null,
                                modifier = Modifier
                                    .fillMaxWidth()
                                    .height(if (currentSlideIndex == 0) 375.dp else 302.dp)
                                    .padding(top = if (currentSlideIndex == 0) 16.dp else 0.dp)
                            )
                            Image(
                                painter = painterResource(R.drawable.ten),
                                contentDescription = null,
                                modifier = Modifier
                                    .width(381.dp)
                                    .height(45.dp)
                                    .align(Alignment.TopCenter)
                                    .offset(y = if (currentSlideIndex == 0) 365.dp else 282.dp) // Смещение относительно верха Box
                            )
                        }
                    }
                    if (currentSlideIndex != 0) {
                        Spacer(modifier = Modifier.height(85.dp))
                        Text(
                            text = slides[currentSlideIndex].title1,
                            fontSize = 34.sp,
                            color = Block,
                            textAlign = TextAlign.Center,
                            modifier = Modifier.padding(top = 16.dp, bottom = 5.dp)
                        )
                        Text(
                            text = slides[currentSlideIndex].title2,
                            fontSize = 34.sp,
                            color = Block,
                            textAlign = TextAlign.Center,
                            modifier = Modifier.padding(top = 3.dp)
                        )
                        Spacer(modifier = Modifier.height(10.dp))
                        Text(
                            text = slides[currentSlideIndex].title3,
                            fontSize = 16.sp,
                            color = SubTextLight,
                            textAlign = TextAlign.Center,
                            modifier = Modifier.padding(8.dp)
                        )
                    }
                }
            }

            Spacer(modifier = Modifier.height(36.dp))

            Box(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(horizontal = 16.dp),
                contentAlignment = Alignment.Center
            ) {
                Row(
                    modifier = Modifier.fillMaxWidth(0.35f),
                    horizontalArrangement = Arrangement.spacedBy(12.dp),
                ) {
                    slides.forEachIndexed { index, _ ->
                        Box(
                            modifier = Modifier
                                .width(if (index == currentSlideIndex) 43.dp else 28.dp)
                                .height(6.dp)
                                .clip(RoundedCornerShape(20.dp))
                                .background(
                                    color = if (index == currentSlideIndex)
                                        Block
                                    else
                                        Disable
                                )
                        )
                    }
                }
            }

            Spacer(modifier = Modifier.height(16.dp))
            Column(
                modifier = Modifier.fillMaxSize(),
                verticalArrangement = Arrangement.Bottom,
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                Button(
                    modifier = Modifier
                        .fillMaxWidth(0.9f)
                        .height(55.dp),
                    shape = RoundedCornerShape(10.dp),
                    colors = ButtonDefaults.buttonColors(
                        containerColor = Block,
                        contentColor = Color(android.graphics.Color.parseColor("#FDD9B5"))
                    ),
                    onClick = {
                        if (currentSlideIndex < slides.size - 1) {
                            currentSlideIndex++
                        } else {
                            navController.navigate(Screen.Home.route)
                        }
                    }
                ) {
                    Text(
                        slides[currentSlideIndex].buttonText,
                        color = Textt,
                        fontSize = 14.sp,
                    )
                }
                Spacer(modifier = Modifier.height(48.dp))
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun Details(
    navController: NavController,
    collapsedMaxLine: Int = 3,
) {
    var isExpanded by remember { mutableStateOf(false) }
    val imageList = remember {
        mutableStateListOf(
            Image(1, R.drawable.bluekrosmini),
            Image(2, R.drawable.orangekros),
            Image(3, R.drawable.blueorangekros),
            Image(4, R.drawable.blackkros),
            Image(5, R.drawable.whitebluekros)
        )
    }
    var selectedImage by remember { mutableStateOf(R.drawable.bluekrosbig) }
    Scaffold(
        topBar = {
            TopAppBar(
                title = {},
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Color(android.graphics.Color.parseColor("#EFEFEF")),
                ),
                modifier = Modifier,
                actions = {
                    Row(
                        modifier = Modifier
                            .fillMaxWidth(),
                        horizontalArrangement = Arrangement.SpaceBetween,
                        verticalAlignment = Alignment.CenterVertically,

                        ) {
                        Box(
                            modifier = Modifier
                                .padding(10.dp)
                                .size(40.dp)
                                .background(
                                    Color.White,
                                    shape = CircleShape
                                )

                        ) {
                            IconButton(onClick = {
                                navController.navigate(Screen.Home.route)
                            }) {
                                Icon(
                                    imageVector = Icons.Default.KeyboardArrowLeft,
                                    contentDescription = "",
                                    tint = Color.Black
                                )
                            }
                        }
                        Text(
                            text = "Sneaker Shop",
                            fontSize = 17.sp,
                            color = Color.Black,
                            textAlign = TextAlign.Center
                        )

                        BadgedBox(
                            modifier = Modifier.align(Alignment.CenterVertically),
                            badge = {
                                Badge { }
                            }
                        ) {
                            Box(
                                modifier = Modifier
                                    .size(44.dp)
                                    .background(Block, CircleShape)
                            ) {
                                Image(
                                    painter = painterResource(id = R.drawable.bag2),
                                    contentDescription = "",
                                    modifier = Modifier
                                        .size(24.dp)
                                        .align(Alignment.Center)
                                )
                            }
                        }
                    }


                }
            )
        }
    ) { paddingValues ->
        LazyColumn(
            modifier = Modifier
                .padding(paddingValues)
                .background(Color(android.graphics.Color.parseColor("#EFEFEF")))
                .fillMaxSize(),
        ) {
            item {
                Text(
                    text = "Nike Air Max 270 \nEssential",
                    fontSize = 30.sp,
                    color = Color.Black,
                    modifier = Modifier.padding(8.dp)
                )
                Text(
                    text = "Men’s Shoes",
                    fontSize = 15.sp,
                    modifier = Modifier.padding(8.dp),
                    color = Color.Gray
                )
                Text(
                    text = "₽179.39",
                    fontSize = 20.sp,
                    fontWeight = FontWeight.Light,
                    color = Color.Black,
                    modifier = Modifier.padding(8.dp)
                )

                Box(
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(300.dp), // Задаём фиксированную высоту для Box
                    contentAlignment = Alignment.Center
                ) {
                    Image(
                        painter = painterResource(id = selectedImage),
                        contentDescription = "",
                        modifier = Modifier
                            .size(200.dp)
                            .align(Alignment.Center),
                    )
                    Image(
                        painter = painterResource(id = R.drawable.poloska),
                        contentDescription = "",
                        modifier = Modifier
                            .size(250.dp)
                            .align(Alignment.Center)
                            .padding(top = 110.dp)
                    )
                }

                LazyRow(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(horizontal = 16.dp),
                    horizontalArrangement = Arrangement.spacedBy(8.dp)
                ) {
                    items(imageList) { image ->
                        Box(
                            modifier = Modifier
                                .size(60.dp)
                                .background(Color.White, shape = CircleShape)
                                .clickable { selectedImage = image.img}
                        ) {
                            Image(
                                painter = painterResource(id = image.img),
                                contentDescription = "Image${image.id}}",
                                modifier = Modifier
                                    .size(40.dp)
                                    .align(Alignment.Center)
                            )
                        }
                    }
                }
                Column {
                    Text(//Описание с возможностью разворачивания
                        text = "Вставка Max Air 270 обеспечивает непревзойденный комфорт в течение всего дня. Изящный дизайн делает эти кросовки совершенством.",
                        color = Color.Black,
                        fontSize = 14.sp,
                        fontWeight = FontWeight.SemiBold,
                        maxLines = if (isExpanded) Int.MAX_VALUE else collapsedMaxLine,
                        overflow = TextOverflow.Ellipsis,//TextOverflow.Ellipsis добавляет многоточие при обрезании
                        modifier = Modifier.padding(12.dp)
                    )

                    Text(
                        text = if (isExpanded) "Свернуть" else "Показать полностью",
                        color = Color(android.graphics.Color.parseColor("#48B2E7")),
                        modifier = Modifier
                            .align(Alignment.End)
                            .clickable { isExpanded = !isExpanded }
                            .padding(12.dp),
                        fontSize = 14.sp
                    )
                }

                Row(
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Box(
                        modifier = Modifier
                            .padding(10.dp)
                            .size(40.dp)
                            .background(
                                Color(android.graphics.Color.parseColor("#EFEFEF")),
                                shape = CircleShape
                            )
                    ) {
                        IconButton(onClick = {
                            navController.navigate("")
                        }) {
                            Icon(
                                imageVector = Icons.Default.FavoriteBorder,
                                contentDescription = "",
                                tint = Color.Black
                            )
                        }
                    }
                    Button(
                        onClick = { navController.navigate("") },
                        modifier = Modifier
                            .weight(1f) // Занимает оставшееся пространство
                            .padding(24.dp)
                            .height(54.dp),
                        colors = ButtonDefaults.buttonColors(
                            containerColor = Color(android.graphics.Color.parseColor("#03A9F4"))
                        ),
                        shape = RoundedCornerShape(8.dp)
                    ) {
                        Text(
                            text = "Добавлено",
                            color = Color.White,
                            fontSize = 18.sp,
                            modifier = Modifier
                        )
                    }
                }
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun Favorite(navController: NavController) {
    val categoryListElements = remember {
        mutableStateListOf(
            CategoryElements(
                1,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                2,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                3,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                4,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
            CategoryElements(
                5,
                R.drawable.bluekrosmini,
                "Best Seller",
                "Nike Air Max",
                "₽752.00"
            ),
        )
    }
    Scaffold(
        modifier = Modifier.systemBarsPadding(),
        bottomBar = { BottomNavigationBarWithBackground2(navController) },
        topBar = {
            TopAppBar(
                title = {},
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Color(android.graphics.Color.parseColor("#EFEFEF")),
                ),
                modifier = Modifier,
                actions = {
                    Row(
                        modifier = Modifier
                            .fillMaxWidth(),
                        horizontalArrangement = Arrangement.SpaceBetween,
                        verticalAlignment = Alignment.CenterVertically,

                        ) {
                        Box(
                            modifier = Modifier
                                .padding(10.dp)
                                .size(40.dp)
                                .background(
                                    Color.White,
                                    shape = CircleShape
                                )

                        ) {
                            IconButton(onClick = {
                                navController.navigate(Screen.Home.route)
                            }) {
                                Icon(
                                    imageVector = Icons.Default.KeyboardArrowLeft,
                                    contentDescription = "",
                                    tint = Color.Black
                                )
                            }
                        }
                        Text(
                            text = "Избранное",
                            fontSize = 17.sp,
                            color = Color.Black,
                            textAlign = TextAlign.Center
                        )
                        Box(
                            modifier = Modifier
                                .padding(10.dp)
                                .size(40.dp)
                                .background(
                                    Color.White,
                                    shape = CircleShape
                                )

                        ) {
                            IconButton(onClick = {}) {
                                Image(
                                    painter = painterResource(id = R.drawable.heartzapoln),
                                    contentDescription = "",
                                    modifier = Modifier.size(18.dp)
                                )
                            }
                        }


                    }
                }
            )
        }
    ) { paddingValues ->
        ProductGrid(
            products = categoryListElements,
            paddingValues = paddingValues,
            onProductClick = { product ->
                navController.navigate("product_details/${product.id}")
            },
            onFavoriteClick = { product ->
                // Добавление в избранное
            },
            onAddToCartClick = { product ->
                // Добавление в корзину
            }
        )
    }
}

@Composable
private fun ProductGrid(
    products: List<CategoryElements>,
    paddingValues: PaddingValues,
    onProductClick: (CategoryElements) -> Unit,
    onFavoriteClick: (CategoryElements) -> Unit,
    onAddToCartClick: (CategoryElements) -> Unit
) {
    LazyVerticalGrid(
        columns = GridCells.Fixed(2),
        contentPadding = PaddingValues(16.dp),
        horizontalArrangement = Arrangement.spacedBy(8.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp),
        modifier = Modifier
            .fillMaxSize()
            .padding(paddingValues)
            .background(Color(android.graphics.Color.parseColor("#EFEFEF")))
    ) {
        items(products) { product ->
            ProductCard(
                product = product,
                onProductClick = { onProductClick(product) },
                onFavoriteClick = { onFavoriteClick(product) },
                onAddToCartClick = { onAddToCartClick(product) }
            )
        }
    }
}

@Composable
private fun ProductCard(
    product: CategoryElements,
    onProductClick: () -> Unit,
    onFavoriteClick: () -> Unit,
    onAddToCartClick: () -> Unit
) {
    Card(
        elevation = CardDefaults.cardElevation(defaultElevation = 10.dp),
        colors = CardDefaults.cardColors(containerColor = Color.White),
        modifier = Modifier
            .padding(5.dp)
            .width(170.dp)
            .clickable(onClick = onProductClick),
        shape = RoundedCornerShape(15.dp)
    ) {
        Column {
            Box(modifier = Modifier.fillMaxWidth()) {
                IconButton(
                    onClick = onFavoriteClick,
                    modifier = Modifier.align(Alignment.TopEnd)
                ) {
                    Image(
                        painter = painterResource(id = R.drawable.heartzapoln),
                        contentDescription = "",
                        modifier = Modifier.size(15.dp)
                    )
                }
            }

            Image(
                painter = painterResource(id = product.Image),
                contentDescription = product.name,
                modifier = Modifier
                    .size(120.dp)
                    .padding(horizontal = 8.dp)
                    .align(Alignment.CenterHorizontally),
                contentScale = ContentScale.Fit
            )

            Column(
                modifier = Modifier.padding(horizontal = 8.dp, vertical = 4.dp)
            ) {
                Text(
                    text = product.title,
                    modifier = Modifier.padding(vertical = 2.dp),
                    fontSize = 16.sp,
                    color = Color.Gray
                )

                Text(
                    text = product.name,
                    modifier = Modifier.padding(vertical = 2.dp),
                    fontSize = 18.sp,
                    color = Color.Black,
                    fontWeight = FontWeight.Medium
                )

                Row(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(top = 4.dp),
                    horizontalArrangement = Arrangement.SpaceBetween,
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Text(
                        text = product.prise,
                        fontSize = 18.sp,
                        color = Color.Black,
                        fontWeight = FontWeight.Bold
                    )

                    IconButton(
                        onClick = onAddToCartClick,
                        modifier = Modifier
                            .size(40.dp)
                            .background(
                                Color(android.graphics.Color.parseColor("#03A9F4")),
                                RoundedCornerShape(topStart = 16.dp, bottomEnd = 16.dp)
                            )
                    ) {
                        Image(
                            painter = painterResource(id = R.drawable.telega),
                            contentDescription = "Добавить в корзину",
                            modifier = Modifier.size(14.dp)
                        )
                    }
                }
            }
        }
    }
}

@Composable
fun BottomNavigationBarWithBackground2(navController: NavController) {
    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(80.dp)
            .background(Background)
            .navigationBarsPadding()
    ) {
        // Фоновое изображение
        Image(
            painter = painterResource(id = R.drawable.bottomnavigationbar),
            contentDescription = "Navigation background",
            modifier = Modifier
                .fillMaxSize(),
            contentScale = ContentScale.FillBounds
        )

        // Получаем текущий маршрут
        val currentRoute = navController.currentBackStackEntryAsState().value?.destination?.route

        // Навигационные элементы
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .align(Alignment.Center),
            horizontalArrangement = Arrangement.SpaceEvenly,
            verticalAlignment = Alignment.CenterVertically
        ) {
            NavigationItem2(
                icon = R.drawable.home_2,
                contentDescription = "Home",
                isSelected = currentRoute == "home",
                onClick = { navController.navigate("HOME") }
            )
            NavigationItem2(
                icon = R.drawable.heart,
                contentDescription = "Favorites",
                isSelected = currentRoute == "favorites",
                onClick = { navController.navigate("FAVORITES") }
            )
            NavigationItem2(
                icon = R.drawable.bag2,
                contentDescription = "Cart",
                isSelected = currentRoute == "cart",
                onClick = { navController.navigate("CART") }
            )
            NavigationItem2(
                icon = R.drawable.notification,
                contentDescription = "Notifications",
                isSelected = currentRoute == "notifications",
                onClick = { navController.navigate("NOTIFICATIONS") }
            )
            NavigationItem2(
                icon = R.drawable.person,
                contentDescription = "Profile",
                isSelected = currentRoute == "profile",
                onClick = { navController.navigate("PROFILE") }
            )
        }
    }
}

@Composable
fun NavigationItem2(
    icon: Int,
    contentDescription: String,
    isSelected: Boolean = false,
    onClick: () -> Unit
) {
    Box(
        modifier = Modifier
            .size(48.dp)
            .then(
                if (isSelected) {
                    Modifier
                        .background(
                            color = Color(0xFF40BFFF),
                            shape = CircleShape
                        )
                        .shadow(
                            elevation = 8.dp,
                            shape = CircleShape,
                        )
                } else {
                    Modifier
                }
            ),
        contentAlignment = Alignment.Center
    ) {
        IconButton(
            onClick = onClick,
            modifier = Modifier.size(48.dp)
        ) {
            Image(
                painter = painterResource(id = icon),
                contentDescription = contentDescription,
                modifier = Modifier.size(24.dp),
                colorFilter = if (isSelected) {
                    ColorFilter.tint(Color.White)
                } else {
                    ColorFilter.tint(Color(0xFF9098B1))
                }
            )
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun Search(navController: NavController) {
    var text1 by remember { mutableStateOf("Поиск") }
    var list = remember {
        mutableStateListOf(
            Objekt(
                "New Shoes"
            ),
            Objekt(
                "Nike Top Shoes"
            ),
            Objekt(
                "Nike Air Force"
            ),
            Objekt(
                "Shoes"
            ),
            Objekt(
                "Snakers Nike Shoes"
            ),
            Objekt(
                "Regular Shoes"
            ),
        )
    }
    Scaffold(
        topBar = {
            TopAppBar(
                title = {},
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Color(android.graphics.Color.parseColor("#EFEFEF"))

                ),
                actions = {
                    Row(
                        modifier = Modifier.fillMaxWidth(),
                        verticalAlignment = Alignment.CenterVertically
                    ) {
                        Box(
                            modifier = Modifier
                                .padding(10.dp)
                                .size(40.dp)
                                .background(color = Color.White, shape = CircleShape)
                        ) {
                            IconButton(onClick = {}) {
                                Icon(
                                    imageVector = Icons.Default.KeyboardArrowLeft,
                                    contentDescription = null,
                                    tint = Color.Black,
                                    modifier = Modifier.clickable {
                                        navController.navigate(Screen.Home.route)
                                    }
                                )
                            }

                        }

                        Text(
                            text = "Поиск",
                            color = Color.Black,
                            modifier = Modifier.padding(start = 90.dp)

                        )

                    }
                }
            )
        }
    ) { paddingValues ->
        Box(
            modifier = Modifier
                .padding(paddingValues)
                .background(Color(android.graphics.Color.parseColor("#EFEFEF")))

        ) {
            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .background(Color(android.graphics.Color.parseColor("#EFEFEF")))
            ) {
                Row(
                    horizontalArrangement = Arrangement.Center,
                    verticalAlignment = Alignment.CenterVertically,
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(14.dp)
                ) {
                    TextField(
                        value = text1,
                        onValueChange = {
                            text1 = it
                        },
                        maxLines = 1,
                        shape = RoundedCornerShape(20.dp),
                        colors = TextFieldDefaults.colors(
                            focusedContainerColor = Color.White, // Цвет фона текстового поля, когда оно в фокусе
                            unfocusedContainerColor = Color.White, // Цвет фона текстового поля, когда оно не в фокусе
                            disabledContainerColor = Color.White, // Цвет фона текстового поля, когда оно отключено (disabled)
                            focusedIndicatorColor = Color.Transparent, // Цвет рамки (индикатора) текстового поля, когда оно в фокусе
                            unfocusedIndicatorColor = Color.Transparent, // Цвет рамки (индикатора) текстового поля, когда оно не в фокусе
                            focusedLabelColor = Color.Gray, // Цвет метки (label), когда текстовое поле в фокусе
                            unfocusedLabelColor = Color.Gray, // Цвет метки (label), когда текстовое поле не в фокусе
                            focusedTextColor = Color.Black,//цвет когда вводится текст и он в фокусе
                            unfocusedTextColor = Color.Black//цвет когда вводится текст и он в не в фокусе
                        ),
                        leadingIcon = {
                            Icon(
                                imageVector = Icons.Default.Search,
                                contentDescription = null,
                                tint = Color.Gray
                            )
                        },
                        trailingIcon = {
                            Image(
                                painter = painterResource(id = R.drawable.micro),
                                contentDescription = null,
                                modifier = Modifier.size(25.dp)
                            )
                        }


                    )
                }
                Spacer(modifier = Modifier.height(16.dp))

                LazyColumn {
                    items(list.size) { index ->
                        card(list = list[index])
                    }
                }

            }

        }

    }
}

@Composable
fun card(list: Objekt) {
    Row {
        Image(
            painter = painterResource(id = R.drawable.baselinetime),
            contentDescription = null,
            modifier = Modifier
                .size(40.dp)
                .padding(8.dp)
        )
        Text(
            text = list.name,
            modifier = Modifier.padding(8.dp),
            color = Color.Black
        )
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun Checkout(navController: NavController) {
    var email by remember { mutableStateOf("Email") }
    var phone by remember { mutableStateOf("Телефон") }

    Scaffold(
        modifier = Modifier.systemBarsPadding(),
        // Используем BasketBar2 в качестве нижней панели навигации
        bottomBar = {
            BasketBar2(navController = navController)
        },
        topBar = {
            TopAppBar(
                title = {},
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Color(android.graphics.Color.parseColor("#EFEFEF")),
                ),
                actions = {
                    Row(
                        modifier = Modifier.fillMaxWidth(),
                        verticalAlignment = Alignment.CenterVertically,
                    ) {
                        Box(
                            modifier = Modifier
                                .padding(10.dp)
                                .size(40.dp)
                                .background(Color.White, shape = CircleShape)
                        ) {
                            IconButton(onClick = { navController.navigate("HOME") }) {
                                Icon(
                                    imageVector = Icons.Default.KeyboardArrowLeft,
                                    contentDescription = "",
                                    tint = Color.Black
                                )
                            }
                        }

                        Text(
                            text = "Корзина",
                            fontSize = 17.sp,
                            color = Color.Black,
                            textAlign = TextAlign.Center,
                            modifier = Modifier.padding(start = 80.dp)
                        )
                    }
                }
            )
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .background(Color(android.graphics.Color.parseColor("#EFEFEF")))
        ) {
            ContactCard(
                email = email,
                phone = phone,
                onEmailChange = { email = it },
                onPhoneChange = { phone = it }
            )
        }
    }
}

@Composable
fun ContactCard(
    email: String,
    phone: String,

    onEmailChange: (String) -> Unit,
    onPhoneChange: (String) -> Unit
) {
    var isEditable by remember { mutableStateOf(false) }
    var isEditable2 by remember { mutableStateOf(false) }
    var isEditMode by remember { mutableStateOf(true) }
    var isEditModeDob by remember { mutableStateOf(true) }
    var star by remember { mutableStateOf("********") }



    Column(
        modifier = Modifier
            .verticalScroll(rememberScrollState())
            .clip(RoundedCornerShape(16.dp))
            .background(Color.White)
            .fillMaxSize()
            .padding(8.dp)

    ) {
        Text(
            text = "Контактная информация",
            modifier = Modifier.padding(bottom = 8.dp),
            color = Color.Black
        )

        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Box(
                modifier = Modifier
                    .clip(RoundedCornerShape(16.dp))
                    .background(Color(android.graphics.Color.parseColor("#EFEFEF")))
            ) {
                IconButton(onClick = { }) {
                    Icon(
                        imageVector = Icons.Default.MailOutline,
                        contentDescription = null,
                        tint = Color.Black
                    )
                }
            }

            BasicTextField(
                value = email,
                textStyle = TextStyle(color = Color.Gray),
                onValueChange = { if (isEditable) onEmailChange(it) },
                enabled = isEditable,
                modifier = Modifier
                    .weight(1f)
                    .background(Color.Transparent)
                    .padding(8.dp),
                decorationBox = { innerTextField ->
                    Column {
                        Text(
                            text = "emmanuel@gmail.com",
                            color = Color.Black,
                        )
                        innerTextField()
                    }
                },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email)
            )

            IconButton(onClick = { isEditable = !isEditable }) {
                Icon(
                    imageVector = if (isEditable) Icons.Default.Done else Icons.Default.Edit,
                    contentDescription = null,
                    tint = Color.Gray
                )
            }
        }

        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(top = 8.dp),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Box(
                modifier = Modifier
                    .clip(RoundedCornerShape(16.dp))
                    .background(Color(android.graphics.Color.parseColor("#EFEFEF")))
            ) {
                IconButton(onClick = { }) {
                    Icon(
                        imageVector = Icons.Default.Phone,
                        contentDescription = null,
                        tint = Color.Black
                    )
                }
            }

            BasicTextField(
                value = phone,
                textStyle = TextStyle(color = Color.Gray),
                onValueChange = { if (isEditable2) onPhoneChange(it) },
                enabled = isEditable2,
                modifier = Modifier
                    .weight(1f)
                    .background(Color.Transparent)
                    .padding(8.dp),
                decorationBox = { innerTextField ->
                    Column {
                        Text(
                            text = "+234-811-732-5298",
                            color = Color.Black,
                            style = TextStyle(fontStyle = FontStyle.Italic),
                        )
                        innerTextField()
                    }
                },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number)
            )

            IconButton(onClick = { isEditable2 = !isEditable2 }) {
                Icon(
                    imageVector = if (isEditable2) Icons.Default.Done else Icons.Default.Edit,
                    contentDescription = null,
                    tint = Color.Gray
                )
            }
        }

        // Секция адреса
        Text(
            modifier = Modifier.padding(top = 8.dp),
            text = "Адрес",
            color = Color.Black,
            fontSize = 20.sp
        )

        Row(
            modifier = Modifier
                .fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Text(
                text = "1082 Аэропорт, Нигерии",
                color = Color.Black
            )

            IconButton(onClick = { isEditMode = !isEditMode }) {
                Icon(
                    imageVector = if (isEditMode) Icons.Default.Edit else Icons.Default.KeyboardArrowDown,
                    contentDescription = null,
                    tint = Color.Gray
                )
            }
        }

        Box(modifier = Modifier.fillMaxSize()) {
            Image(
                painter = painterResource(id = R.drawable.map),
                contentDescription = null,
                contentScale = ContentScale.Crop,
                modifier = Modifier.fillMaxSize()
            )
            // Затемняющий слой
            Box(
                modifier = Modifier
                    .matchParentSize()
                    .fillMaxSize()
                    .background(Color.Black.copy(alpha = 0.5f),  shape = RoundedCornerShape(16.dp)) // Здесь вы можете регулировать значение alpha для изменения степени затемнения
            )

            Column(
                verticalArrangement = Arrangement.Center,
                modifier = Modifier.fillMaxSize(),
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                Text(
                    text = "Посмотреть на карте",
                    modifier = Modifier
                        .padding(16.dp),
                    color = Color.White,

                    )
                Spacer(modifier = Modifier.height(6.dp))
                Image(
                    painter = painterResource(id = R.drawable.minikorzinka),
                    contentDescription = null,
                    modifier = Modifier
                        .padding(6.dp)
                        .size(60.dp),
                )

            }


        }

        Text(
            text = "Способ оплаты"
        )
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(top = 8.dp),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Box(
                modifier = Modifier
                    .clip(RoundedCornerShape(16.dp))
                    .background(Color(android.graphics.Color.parseColor("#EFEFEF")))
            ) {
                IconButton(onClick = { }) {
                    Image(
                        painter = painterResource(id = R.drawable.dblcard),
                        contentDescription = null,
                        modifier = Modifier.size(25.dp)
                    )
                }
            }

            BasicTextField(
                value = star,
                textStyle = TextStyle(color = Color.Gray),
                onValueChange = { if (isEditable2) onPhoneChange(it) },
                enabled = isEditable2,

                modifier = Modifier
                    .weight(1f)
                    .background(Color.Transparent)
                    .padding(8.dp),
                decorationBox = { innerTextField ->
                    Column {
                        Text(
                            text = "Добавить",
                            color = Color.Black,
                            style = TextStyle(fontStyle = FontStyle.Italic),
                        )
                        innerTextField()
                    }
                },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number)
            )

            IconButton(onClick = { }) {
                Icon(
                    imageVector = Icons.Default.KeyboardArrowDown,
                    contentDescription = null,
                    tint = Color.Gray
                )
            }
        }


    }

}

@Composable
fun BasketBar2(navController: NavController) {
    var show by remember { mutableStateOf(false) }

    // Удаляем пустой NavigationBar и Box
    Column(
        modifier = Modifier
            .background(Color(android.graphics.Color.parseColor("#EFEFEF")))
            .fillMaxWidth()
            .padding(
                start = 12.dp,
                end = 12.dp,
                bottom = 12.dp,
                top = 12.dp
            )
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = 6.dp),
            horizontalArrangement = Arrangement.SpaceBetween // Распределяет элементы по краям
        ) {
            Text(
                text = "Сумма",
                color = Color.Black
            )
            Text(
                text = "₽753.95",
                color = Color.Black
            )
        }

        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = 16.dp),
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            Text(
                text = "Доставка",
                color = Color.Black
            )
            Text(
                text = "₽60.20",
                color = Color.Black
            )
        }
        Text(
            text = "---------------------------------------------------------------------",
            color = Color.Gray,
            modifier = Modifier.padding(start = 12.dp, end = 12.dp)

        )
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = 16.dp),
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            Text(
                text = "Итого",
                color = Color.Black
            )
            Text(
                text = "₽814.15",
                color = Color(android.graphics.Color.parseColor("#48B2E7"))
            )
        }

        Button(
            onClick = { show = true },
            modifier = Modifier
                .fillMaxWidth()
                .padding(24.dp)
                .height(54.dp),
            colors = ButtonDefaults.buttonColors(
                containerColor = Color(android.graphics.Color.parseColor("#03A9F4"))
            ),
            shape = RoundedCornerShape(8.dp)
        ) {
            Text(
                text = "Оформить заказ",
                color = Color.White,
                fontSize = 18.sp
            )
        }

        OrderScreen(
            show = show,
            onDismiss = { show = false },
            navController = navController
        )
    }
}
@Composable
fun OrderScreen(
    show: Boolean,
    onDismiss: () -> Unit,
    navController: NavController
) {
    if (show) {
        Column (
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally,
            modifier = Modifier.fillMaxSize()
        ) {
            AlertDialog(
                onDismissRequest = onDismiss,
                containerColor = Color.White,
                titleContentColor = Color.Black,
                icon = {
                    Image(
                        painter = painterResource(id = R.drawable.konfeti),
                        contentDescription = null
                    )
                },
                title = {
                    Text(
                        text = "Вы успешно оформили заказ",
                        textAlign = TextAlign.Center,
                        modifier = Modifier.fillMaxWidth()
                    )
                },
                confirmButton = {
                    Button(
                        onClick = {
                            onDismiss()
                            navController.navigate(Screen.Home.route)
                        },
                        modifier = Modifier
                            .fillMaxWidth()
                            .padding(14.dp)
                            .height(54.dp)
                            .align(alignment = Alignment.CenterHorizontally),
                        colors = ButtonDefaults.buttonColors(
                            containerColor = Color(android.graphics.Color.parseColor("#03A9F4"))
                        ),
                        shape = RoundedCornerShape(8.dp)
                    ) {
                        Text(
                            text = "Вернуться к покупкам",
                            color = Color.White,
                            fontSize = 18.sp,
                            textAlign = TextAlign.Center
                        )
                    }


                },
                dismissButton = {

                }
            )

        }

    }
}

@Composable
fun ForgotPassword(navController: NavController) {
    var openDialog by remember { mutableStateOf(false) }
    var showToast by remember { mutableStateOf(false) }
    var text by remember { mutableStateOf("") }
    val emailState = remember { mutableStateOf("") }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color.White)
    ) {
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(horizontal = 16.dp)
        ) {
            Box(
                modifier = Modifier
                    .padding(top = 80.dp)
                    .size(44.dp)
                    .background(
                        Background,
                        shape = CircleShape
                    )
            ) {
                Icon(
                    imageVector = Icons.Default.KeyboardArrowLeft,
                    contentDescription = null,
                    modifier = Modifier
                        .align(Alignment.Center)
                        .size(24.dp)
                        .clickable {
                            navController.navigate(Screen.RegisterAccount.route)
                        }
                )
            }

            // Привет!
            Text(
                text = "Забыл Пароль",
                fontSize = 32.sp,
                color = Color.Black, // Замените на вашу цветовую переменную (например, Textt)
                modifier = Modifier
                    .align(Alignment.CenterHorizontally)
                    .padding(top = 8.dp)
            )

            // Подзаголовок
            Text(
                text = "Введите Свою Учетную Запись\nДля Сброса",
                fontSize = 18.sp,
                color = Color.Gray,
                textAlign = TextAlign.Center,
                modifier = Modifier
                    .fillMaxWidth()
                    .align(Alignment.CenterHorizontally)
                    .padding(top = 16.dp, bottom = 42.dp)
                    .width(271.dp)
            )

            // Email Input
            RoundedCornerPassword(
                text = emailState.value,
                label = "xyz@gmail.com",
            ) {
                emailState.value = it
            }

            Spacer(modifier = Modifier.height(50.dp))

            ButtonMissPassword(
                text = "Отправить",
                onClick = { openDialog = true }
            )

            // Использование эффекта размытия с Accompanist
            if (openDialog) {
                Dialog(onDismissRequest = { openDialog = false }) {
                    Surface(
                        modifier = Modifier
                            .fillMaxWidth(),
                        shape = RoundedCornerShape(16.dp),
                        color = Color.White
                    ) {
                        Column(
                            modifier = Modifier.fillMaxWidth(),
                            horizontalAlignment = Alignment.CenterHorizontally,
                            verticalArrangement = Arrangement.Center
                        ) {
                            Box(
                                modifier = Modifier
                                    .padding(top = 30.dp, bottom = 10.dp)
                                    .size(44.dp)
                                    .background(
                                        Accent,
                                        shape = CircleShape
                                    )
                            ) {
                                Icon(
                                    painter = painterResource(id = R.drawable.emailpopupsvg),
                                    contentDescription = null,
                                    modifier = Modifier
                                        .align(Alignment.Center)
                                        .size(24.dp),
                                    tint = Color.White // Устанавливаем белый цвет иконки
                                )
                            }
                            Text(
                                text = "Проверьте Ваш Email",
                                fontSize = 16.sp,
                                color = Textt,
                                modifier = Modifier.padding(vertical = 8.dp) // Добавляем отступы для текста
                            )
                            Text(
                                text = "Мы Отправили Код Восстановления Пароля На Вашу Электронную Почту.",
                                fontSize = 16.sp,
                                color = SubTextDark,
                                textAlign = TextAlign.Center, // Выравниваем текст по центру
                                modifier = Modifier.padding(horizontal = 8.dp) // Добавляем отступы
                            )
                            Spacer(modifier = Modifier.height(30.dp))
                        }
                    }
                }
            }
            LaunchedEffect(openDialog) {
                delay(2000)
                showToast = false
                navController.navigate(Screen.Verification.route) {
                    popUpTo(navController.graph.startDestinationId) {
                        inclusive = true
                    }
                }
            }
        }
    }
}

@Composable
fun RegisterAccount(navController: NavController) {
    var email by remember { mutableStateOf("") }
    var name by remember { mutableStateOf("") }
    var pass by remember { mutableStateOf("") }

    val nameState = remember {
        mutableStateOf("")
    }
    val emailState = remember {
        mutableStateOf("")
    }
    val passwordState = remember {
        mutableStateOf("")
    }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color.White)
    ) {
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = 16.dp)
        ) {
            Box(
                modifier = Modifier
                    .padding(top = 80.dp)
                    .size(44.dp)
                    .background(
                        Background,
                        shape = CircleShape
                    )
            ) {
                Icon(
                    imageVector = Icons.Default.KeyboardArrowLeft,
                    contentDescription = null,
                    modifier = Modifier
                        .align(Alignment.Center)
                        .size(24.dp)
                        .clickable {
                            navController.navigate(Screen.RegisterAccount.route)
                        }
                )
            }
            // Привет!
            Text(
                text = "Регистрация",
                fontSize = 32.sp,
                modifier = Modifier
                    .align(Alignment.CenterHorizontally)
                    .padding(top = 8.dp)
            )

            // Подзаголовок
            Text(
                text = "Заполните Свои Данные Или Продолжите Через Социальные Медиа",
                fontSize = 16.sp,
                color = SubTextDark,
                textAlign = TextAlign.Center,
                modifier = Modifier
                    .align(Alignment.CenterHorizontally)
                    .padding(top = 16.dp, bottom = 24.dp)
                    .fillMaxWidth(0.85f)
            )

            Text(
                text = "Ваше имя",
                fontSize = 16.sp,
                modifier = Modifier.padding(top = 16.dp, bottom = 16.dp)
            )

            RoundedCornerPassword(
                text = nameState.value,
                label = "xxxxxxxx",
            ) {
                nameState.value = it
            }

            // Email Label
            Text(
                text = "Email",
                fontSize = 16.sp,
                modifier = Modifier.padding(bottom = 10.dp, top = 10.dp)
            )

            RoundedCornerPassword(
                text = emailState.value,
                label = "xyz@gmail.com",
            ) {
                emailState.value = it
            }

            // Пароль Label
            Text(
                text = "Пароль",
                fontSize = 16.sp,
                modifier = Modifier.padding(top = 10.dp, bottom = 10.dp)
            )

            RoundedCorner(
                text = passwordState.value,
                label = "••••••••",
            ) {
                passwordState.value = it
            }

            Row(
                modifier = Modifier.padding(top = 8.dp, bottom = 32.dp),
                verticalAlignment = Alignment.CenterVertically
            ) {
                Box(
                    modifier = Modifier
                        .size(18.dp)
                        .background(Background)
                        .padding()
                        .clip(RoundedCornerShape(6.dp))
                ) {
                    Image(
                        painter = painterResource(id = R.drawable.otm),
                        contentDescription = null,
                        modifier = Modifier
                            .width(6.dp)
                            .align(Alignment.Center)
                            .height(7.5.dp)
                    )
                }
                Spacer(modifier = Modifier.width(12.dp))
                Text(
                    text = "Даю согласие на обработку\nперсональных данных",
                    fontSize = 16.sp,
                    color = Hint,
                    modifier = Modifier.fillMaxWidth(),
                    textDecoration = TextDecoration.Underline
                )
            }

            // Кнопка входа
            LoginButton(
                text = "Зарегистрироваться",
                navController = navController
            )

            // Создание пользователя
            Row(
                verticalAlignment = Alignment.Bottom,
                horizontalArrangement = Arrangement.Center,
                modifier = Modifier
                    .fillMaxSize()
                    .padding(vertical = 50.dp),
            ) {
                Text(
                    text = "Есть аккаунт?",
                    color = Hint,
                    fontSize = 16.sp
                )
                Text(
                    text = "Войти",
                    color = Color.Black,
                    fontSize = 16.sp,
                    modifier = Modifier.clickable {
                        navController.navigate(Screen.SignIn.route)
                    }
                )
            }
        }
    }
}
@Composable
fun Verification(navController: NavController) {
    var timeLeft by remember { mutableStateOf(30) }
    var prov1 by remember { mutableStateOf("") }
    var prov2 by remember { mutableStateOf("") }
    var prov3 by remember { mutableStateOf("") }
    var prov4 by remember { mutableStateOf("") }
    var prov5 by remember { mutableStateOf("") }
    var prov6 by remember { mutableStateOf("") }

    // Состояние для отслеживания ошибки
    var isError by remember { mutableStateOf(false) }

    // Функция проверки пароля
    fun checkPassword(): Boolean {
        val password = prov1 + prov2 + prov3 + prov4 + prov5 + prov6
        return password != "000000"
    }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color.White)
    ) {
        Column(
            modifier = Modifier
                .fillMaxSize()
        ) {
            Box(
                modifier = Modifier
                    .padding(top = 80.dp)
                    .padding(horizontal = 16.dp)
                    .size(44.dp)
                    .background(
                        Background,
                        shape = CircleShape
                    )
            ) {
                Icon(
                    imageVector = Icons.Default.KeyboardArrowLeft,
                    contentDescription = null,
                    modifier = Modifier
                        .align(Alignment.Center)
                        .size(24.dp)
                        .clickable {
                            navController.navigate(Screen.RegisterAccount.route)
                        }
                )
            }

            Text(
                text = "OTP Проверка",
                color = Textt,
                fontSize = 32.sp,
                modifier = Modifier
                    .align(Alignment.CenterHorizontally)
                    .padding(top = 8.dp)
            )

            Text(
                text = "Пожалуйста, Проверьте Свою\nЭлектронную Почту, Чтобы Увидеть Код\nПодтверждения",
                fontSize = 16.sp,
                color = SubTextDark,
                textAlign = TextAlign.Center,
                modifier = Modifier
                    .fillMaxWidth()
                    .align(Alignment.CenterHorizontally)
                    .padding(top = 8.dp, bottom = 16.dp)
            )
            Text(
                text = "OTP Код",
                color = Textt,
                fontSize = 21.sp,
                modifier = Modifier
                    .align(Alignment.Start)
                    .padding(top = 8.dp, bottom = 10.dp,)
                    .padding(horizontal = 16.dp)
            )

            Row(
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically,
                modifier = Modifier.fillMaxWidth().padding(horizontal = 16.dp)
            ) {
                // Создаем список полей для упрощения кода
                val fields = listOf(
                    prov1 to { newText: String -> prov1 = newText },
                    prov2 to { newText: String -> prov2 = newText },
                    prov3 to { newText: String -> prov3 = newText },
                    prov4 to { newText: String -> prov4 = newText },
                    prov5 to { newText: String -> prov5 = newText },
                    prov6 to { newText: String -> prov6 = newText }
                )

                fields.forEach { (value, onValueChange) ->
                    TextField(
                        value = value,
                        onValueChange = { newText ->
                            if (newText.length <= 1 && newText.all { it.isDigit() }) {
                                onValueChange(newText)
                            }
                        },
                        modifier = Modifier
                            .width(45.dp)
                            .height(85.dp)
                            .padding(2.dp)
                            .border(
                                width = if (isError) 2.dp else 0.dp,
                                color = if (isError) Color.Red else Color.Transparent,
                                shape = RoundedCornerShape(8.dp)
                            ),
                        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number),
                        shape = RoundedCornerShape(8.dp),
                        colors = TextFieldDefaults.colors(
                            focusedContainerColor =  Color(0xFFE0E0E0),
                            unfocusedContainerColor =  Color(0xFFE0E0E0),
                            disabledContainerColor = Color(0xFFE0E0E0),
                            focusedIndicatorColor = Color.Transparent,
                            unfocusedIndicatorColor = Color.Transparent,
                            focusedLabelColor = Color.Gray,
                            unfocusedLabelColor = Color.Gray,
                            focusedTextColor = Color.Black,
                            unfocusedTextColor = Color.Gray
                        ),
                        textStyle = LocalTextStyle.current.copy(
                            textAlign = TextAlign.Center,
                            fontSize = 18.sp
                        ),
                        placeholder = {
                            Text(
                                "",
                                color = Color.Gray
                            )
                        }
                    )
                }
            }

            Row(
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically,
                modifier = Modifier
                    .padding(top = 16.dp)
                    .padding(horizontal = 16.dp)
            ) {
                Text(
                    text = "Отправить заново",
                    fontSize = 12.sp,
                    color = SubTextDark
                )
                Text(
                    text = formatTime(timeLeft),
                    textAlign = TextAlign.End,
                    fontSize = 12.sp,
                    color = SubTextDark,
                    modifier = Modifier.fillMaxWidth()
                )

                LaunchedEffect(key1 = Unit) {
                    while (timeLeft > 0) {
                        delay(1000)
                        timeLeft--
                    }
                }
            }
        }
    }
}

fun formatTime(seconds: Int): String {
    val minutes = seconds / 60
    val remainingSeconds = seconds % 60
    return "%02d:%02d".format(minutes, remainingSeconds)
}

@Composable
fun NavigationComponent(modifier: Modifier = Modifier) {
    val navController = rememberNavController()
    NavHost(
        navController = navController,
        startDestination = Screen.SignIn.route
    ) {
        composable(Screen.SignIn.route) { SignIn(navController) }
        composable(Screen.Onboard.route) { Onboard(navController) }
        composable(Screen.Home.route) { Home(navController) }
        composable(Screen.RegisterAccount.route) { RegisterAccount(navController) }
        composable(Screen.Popular.route) { Popular(navController) }
        composable(Screen.Catalog.route) { Catalog(navController) }
        composable(Screen.ForgotPassword.route) { ForgotPassword(navController) }
        composable(Screen.Verification.route) { Verification(navController) }
        composable(Screen.Details.route) { Details(navController) }
        composable(Screen.Favorite.route) { Favorite(navController) }
        composable(Screen.Checkout.route) { Checkout(navController) }
        composable(Screen.Search.route) { Search(navController) }
    }
}

sealed class Screen(val route: String) {
    object SignIn : Screen("signIn")
    object Onboard : Screen("onboard")
    object Home : Screen("home")
    object RegisterAccount : Screen("registerAccount")
    object Popular : Screen("popular")
    object Catalog : Screen("catalog")
    object ForgotPassword : Screen("forgotPassword")
    object Verification : Screen("verification")
    object Details : Screen("Details")
    object Favorite : Screen("Favorite")
    object Checkout : Screen("Checkout")
    object Search : Screen("Search")
}