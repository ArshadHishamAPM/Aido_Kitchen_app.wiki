activity_main.xml is the page displayed as home page which contains 2 linear layout and 2 image views in it. HomeAct.java controls the navigation to different pages while clicking on these.

HomeAct.java:

At first 2 linear layouts and 2 image views are declared. linear layouts are for Recipes and Diet whiz while image views are for grocery and bar tender. In case of linear layout, we can enter to next page by clicking anywhere on that particular layout. In case of image view, we can enter to next page by clicking only on the image.

    LinearLayout liRecipes, liDiet;
    ImageView ivgrocery,ivbartendar;

Then an onCreate() function is created.When an Activity first call or launched then onCreate(Bundle savedInstanceState) method is responsible to create the activity.Inside the function we are referring the layout activity_main.xml. Then image views and linear layouts are searched using their ids.

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        setContentView(R.layout.activity_main);


        ivgrocery = (ImageView) findViewById(R.id.ivgrocery);
        ivgrocery.setOnClickListener(this);
        ivbartendar= (ImageView)findViewById(R.id.bartendar);
        ivbartendar.setOnClickListener(this);
        liRecipes = (LinearLayout) findViewById(R.id.linearRecipes);
        liRecipes.setOnClickListener(this);
        liDiet = (LinearLayout) findViewById(R.id.Img_Dietwhiz);
        liDiet.setOnClickListener(this);


    }

   
And then onclicking on view, it is redirected to another page according to the id received. Different ids are written in switch case and it will break after entering into an id.

     public void onClick(View v) {


        switch (v.getId()) {
            case R.id.linearRecipes:
                Intent intentRecipesList = new Intent(HomeAct.this, RecipesItemAct.class);
                startActivity(intentRecipesList);
                break;


            case R.id.Img_Dietwhiz:
                Intent intentdietwhiz = new Intent(HomeAct.this, DietwhizAct.class);
                startActivity(intentdietwhiz);
                break;

            case R.id.ivgrocery:
                Intent intentgrocery = new Intent(HomeAct.this, GroceryAct.class);
                startActivity(intentgrocery);
                break;

            case  R.id.bartendar:
                Intent intentBarTendar = new Intent(HomeAct.this, BarTanderVitualWineAct.class);
                startActivity(intentBarTendar);
                break;

         

        }

If the id got is of linearRecipe the page will directed to RecipesItemAct. If the id is of Img_Dietwhiz the page will directed to  DietwhizAct. If the id is of ivgrocery the page will directed to GroceryAct. If the id is of bartender the page will directed to BarTanderVirtualWineAct. These activities are started using startActivity().

### Recipes

On clicking recipes the next page will be RecipesItemAct having layout activity_recipes_item. In the layout on top bar there are 2 buttons Recipes Bookmark and Search Recipes on either side. Also there is a text box with an ADD button. 

RecipesItemAct:

     @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_recipes_item);
        rv = (RecyclerView) findViewById(R.id.recycler_view);
        edtMenu = (EditText) findViewById(R.id.edtMenu);
        btnAdd = (Button) findViewById(R.id.btnAdd);
        btnBookmarkList = (Button) findViewById(R.id.btnBookmarklist);
        btnBookmarkList.setOnClickListener(this);
        btnAdd.setOnClickListener(this);
        btnSearch = (Button) findViewById(R.id.btnRecipesSearch);
        btnSearch.setOnClickListener(this);
        itemArray = new ArrayList<>();
        dbHelper = new DbHelper(RecipesItemAct.this);
    }

In the function onCreate() the buttons,edit text, recycler view are searched using id and listener is linked using setOnClickListener(). An array called itemArray and a dpHelper is initialized.

    protected void onResume() {
        super.onResume();

        if (bookmarkRecipesModels == null) {

        } else {
            bookmarkRecipesModels.clear();
        }


        bookmarkRecipesModels = dbHelper.getRecipeList();
        Log.i("bookmarkreceipelist",String.valueOf(bookmarkRecipesModels.size()));
        mAdapter = new RecipeItemAdapter(RecipesItemAct.this, bookmarkRecipesModels);
        RecyclerView.LayoutManager mLayoutManager = new LinearLayoutManager(getApplicationContext());
        rv.setLayoutManager(mLayoutManager);
        rv.setItemAnimator(new DefaultItemAnimator());
        rv.setAdapter(mAdapter);
        mAdapter.notifyDataSetChanged();


    }

In OnResume() function bookmarkRecipesModels contain recipelist. An adapter and a Layout manager is initialized as mAdapter and mLayoutManager. setLayoutManager() in recycler view will helps in positioning the items, setItemAnimator() helps with animating the items for common operations such as Addition or Removal of item and setAdapter() helps to handle the data collection and bind it to the view. notifyDataSetChanged() notifies that the underlying data has been changed and any View reflecting the data set should refresh itself. S ame process id done on calling OnRestart() function.

     @Override
    protected void onRestart() {
        super.onRestart();
        bookmarkRecipesModels = dbHelper.getRecipeList();
        Log.i("bookmarkreceipelist",String.valueOf(bookmarkRecipesModels.size()));
        mAdapter = new RecipeItemAdapter(RecipesItemAct.this, bookmarkRecipesModels);
        RecyclerView.LayoutManager mLayoutManager = new LinearLayoutManager(getApplicationContext());
        rv.setLayoutManager(mLayoutManager);
        rv.setItemAnimator(new DefaultItemAnimator());
        rv.setAdapter(mAdapter);
        mAdapter.notifyDataSetChanged();
    }

And then onclicking the buttons in the view the id of that certain button is passed in switch case. If the add button is clicked the case with id of btnAdd will run.

    case R.id.btnAdd:

                String menu = edtMenu.getText().toString();
                itemArray.add(menu);
                String imageUri = "drawable://" + R.mipmap.ic_image_not_fount;
                BookmarkRecipesModel bookmarkRecipesModelAdd = new BookmarkRecipesModel();
                bookmarkRecipesModelAdd.setTitle(menu);
                bookmarkRecipesModelAdd.setIngredient("");
                bookmarkRecipesModelAdd.setRank("0");
                bookmarkRecipesModelAdd.setImage(imageUri);
                bookmarkRecipesModelAdd.setOrignalurl("");
                bookmarkRecipesModelAdd.setId("0");
                bookmarkRecipesModels.add(bookmarkRecipesModelAdd);
                dbHelper.addRecipes(menu, "0", "", imageUri, "");
                mAdapter = new RecipeItemAdapter(RecipesItemAct.this, bookmarkRecipesModels);
                RecyclerView.LayoutManager mLayoutManager = new LinearLayoutManager(getApplicationContext());
                rv.setLayoutManager(mLayoutManager);
                rv.setItemAnimator(new DefaultItemAnimator());
                rv.setAdapter(mAdapter);
                mAdapter.notifyDataSetChanged();
                break;    

At first the text in the textbox is stored in menu variable and inserted to an array called ItemArray. A url is given to imageUri for image purpose. Then an object is created for BookRecipesModel whcih is a class made in Model. And then the title of recipe is added as title,the rank is set as 0, Image at the ImageUri added as image. Also it is updated to database using the class dbHelper. Then the list is positioned using layout manage, new one added in the list using item animator and data handled using adapter.

    case R.id.btnBookmarklist:
                Intent intentBookmark = new Intent(RecipesItemAct.this, BookmarkRecipesList.class);
                startActivity(intentBookmark);
                break;

Then it is another case onclicking bookmark recipes, it will redirect to another page BookmarkRecipesLIst. The activity is started using startActivity().

    case R.id.btnRecipesSearch:
                Intent intentsearch = new Intent(RecipesItemAct.this,RecipesList.class);
                startActivity(intentsearch);
                break;

Then it is another case onclicking Search recipes, it will redirect to another page RecipesLIst. The activity is started using startActivity().
    