activity_main.xml is the page displayed as home page which contains 2 linear layout and 2 image views in it. HomeAct.java controls the navigation to different pages while clicking on these.

### HomeAct.java:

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

## Recipes

On clicking recipes the next page will be RecipesItemAct having layout activity_recipes_item. In the layout on top bar there are 2 buttons Recipes Bookmark and Search Recipes on either side. Also there is a text box with an ADD button. 

### RecipesItemAct:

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

## DietWhiz

On clicking diet whiz the next page will be DietWhizAct having layout dietwhiz. In the layout there is a button called MY DIET to add a new diet. Also there is a list view which shows already added diet. 


    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.dietwhiz);
        arraydietdata = new ArrayList<>();
        helper = new DatabaseHalper(this);
        if (arraydietdata.size() == 0) {

            arraydietdata = helper.getAllRecords();
            Log.i("dietlist",arraydietdata.toString());
        }



At first an array is initiated and also database object is initiated. arraydietdata is an array declared from the class DietItemUtility. It has the data about the diet added. If the size of the array is 0, then all the records from database is fetched and stored in arraydietdata.

     mButtonCreate = (Button) findViewById(R.id.btn_logbook);
        
        mListView = (ListView) findViewById(R.id.listview_logbookitem);

        mListView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
               
                DietItemsUtility dietitem = new DietItemsUtility();
                int _id = arraydietdata.get(position).getId();

                
                Intent mIntent = new Intent(DietwhizAct.this,DietSingleRecordAct.class);
                mIntent.putExtra("ItemId",_id);
                startActivity(mIntent);
            }
        });
mButtonCreate refer to MY DIET button and mListView refer to the listview of already added diet. On clicking mListview some parameters are passed contains the positions where clicked, id of the diet clicked. _id contains the id of the diet clicked.And then onclicking it will redirect to a page DietSingleRecordAct with _id using .putExtra().

    array = new ArrayList<String>();
        mButtonCreate.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                Intent mDietIntent = new Intent(DietwhizAct.this, AddDietAct.class);
                startActivity(mDietIntent);

            }
        });

And next, onclicking MY DIET button another page called AddDietAct get opened. And here we can enter details and add new diet.

## Grocery

On clicking Grocery the next page will be GroceryAct having layout activity_grocery. In the layout there is an add button to add store name and groceries. And a list view which lists the added groceries.

    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_grocery);
        helper = new DatabaseHalper(this);
        arraystorename=helper.getAllStoreName();
        Toolbar myToolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(myToolbar);
        TextView textView = (TextView)myToolbar.findViewById(R.id.toolbar_title);
        Log.e("ALLDATA" ,"" +arraystorename);
       

        mButtonAddStore = (Button) findViewById(R.id.btn_AddStore);
      
        mListView = (ListView) findViewById(R.id.lv_groceryitemlist);

Here the components in the layout are searched using id and assigned to different variables. The add button is assigned to variable mButtonAddStore and list of items to mListView.

      mButtonAddStore.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                final Dialog dialog = new Dialog(GroceryAct.this);
                dialog.requestWindowFeature(Window.FEATURE_NO_TITLE);
                dialog.setContentView(R.layout.customedialog);
                Button cancelbutton = (Button) dialog.findViewById(R.id.cancel);
                Button savebutton = (Button) dialog.findViewById(R.id.save);
                final EditText mEditTextAddStoreName = (EditText)dialog.findViewById(R.id.edt_AddStoreName);
                cancelbutton.setOnClickListener(new View.OnClickListener() {
                    @Override
                    public void onClick(View v) {
                        dialog.dismiss();
                    }
                });

                savebutton.setOnClickListener(new View.OnClickListener() {
                    @Override
                    public void onClick(View v) {

                        String StoreName = mEditTextAddStoreName.getText().toString();
                        arraystorename = new ArrayList<StoreNameUtility>();
                        recreate();
                        helper.InsetStoreName(new StoreNameUtility(StoreName));
                        dialog.dismiss();
                    }
                });

                dialog.show();
            }
        });

On clicking add button a dialog box will open having the layout customdialog. The customdialog layout have a textbox and 2 buttons namely add and cancel. Cancel button is assigned to variable cancelbutton and add button to savebutton. Textbox given to mEditTextAddStoreName. On clicking cancel button the dialog box get dismiss. On clicking add button, the text in text box is fetched and converted to string and stored in variable StoreName. Then the page is reloaded then the storename is added to the database.The dialog box is dismissed.

    materialDesignSpinner.setOnItemClickListener(new AdapterView.OnItemClickListener() {
                @Override
                public void onItemClick(AdapterView<?> parent, View view, int position, long id) {

                    GroceryList = parent.getItemAtPosition(position).toString();
                    if(GroceryList != null)
                    {
                        arraygrocerylist = helper.getAllGroceryAddItem(GroceryList);
                    }else{
                        Toast.makeText(GroceryAct.this,"Please select grocery",Toast.LENGTH_SHORT).show();
                    }

On clicking any of the item in the List the parent,position and id of the item is passed. The item is converted to string and stored in GroceryList. If GroceryList is not null get all the details about that item stored in an array arraygrocerylist in the class GroceryAddItemUtility. arraygrocerylist is an object of the class GroceryAddItemUtility which contains itemname,price,weight and image. If the GroceryList is null, it will show a message "Please select grocery".

      for(int i = 0; i < arraygrocerylist.size(); i++)
                    {
                        if(arraygrocerylist.get(i).grocery.equalsIgnoreCase(GroceryList))
                        {
                            array_grocery_Item = new ArrayList<GroceryAddItemUtility>();
                            String G_ItemName = arraygrocerylist.get(i).getItemname().toString();
                            String G_ItemPrice = arraygrocerylist.get(i).getItemprice().toString();
                            String G_ItemWeight = arraygrocerylist.get(i).getItemwieght().toString();
                            byte[] G_ItemPic = arraygrocerylist.get(i).getItemproductimage();
                            array_grocery_Item.add(new GroceryAddItemUtility(GroceryList,G_ItemName,G_ItemPrice,G_ItemWeight,G_ItemPic));
                        }

                    }

Then looping through the arraygrocerylist, we can access name,price,weight and pic of the item selected. These attributes of the item are stored in each of the variables and are inserted to an array called array_grocery_Item.

## BARTENDER

On clicking Bartender the next page will be BarTenderVitualWineAct having layout activity_bartandervitualwine. 

     
        bottelglasss = (ImageView)findViewById(R.id.bottleglass1);
        bottelglasss.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent mIntentStoreItem = new Intent(BarTanderVitualWineAct.this, VirtualWineManager.class);
                startActivity(mIntentStoreItem);

The bottle glass at the right side is searched by id and assigned to variable bottelglass. On clicking the bottle then it is directed to another page VirtualWineManager and startactivity there.

        tabLayout = (TabLayout) findViewById(R.id.bartandervitualwinetabs);
        tabLayout.setupWithViewPager(viewPager);
        for (int i = 0; i < tabLayout.getTabCount(); i++) {
            TabLayout.Tab tab = tabLayout.getTabAt(i);
            RelativeLayout relativeLayout = (RelativeLayout)
                    LayoutInflater.from(this).inflate(R.layout.tab_layout, tabLayout, false);

            TextView tabTextView = (TextView) relativeLayout.findViewById(R.id.tab_title);
            tabTextView.setText(tab.getText());
            tab.setCustomView(relativeLayout);
            tab.select(); 
        if(i==2){
                View view = (View) relativeLayout.findViewById(R.id.tabdivider);
                view.setVisibility(View.GONE);
            }
        }

The bartendervirtualwinetabs are searched with id and stored in a variable called tabLayout. setupWithViewPager will link the given ViewPager and this tabLayout together so that changes in one are automatically reflected in the other. Then a loop is created with counts of tab and each of the tab is accessed using getTabAt(i). The tab_title in tab_layout page have been searched by id and stored in tabTextView. The text got from tab is set as text in tabTextView. If i=2 then the visibility of the tab is set to GONE that is it become invisible.

     private void setupViewPager(ViewPager viewPager) {

        ViewPagerAdapter adapter = new ViewPagerAdapter(getSupportFragmentManager());
        adapter.addFragment(new ManageBarShelfFragment(), "MANAGE BAR SHELF");
        adapter.addFragment(new MyBarShelfFragment(), "MY BAR SHELF CART");
        // adapter.addFragment(new ShoppingFragment(), "SHOPPING");
        viewPager.setAdapter(adapter);
    }
The viewpager is set up here. An adapter is created and initialized. getSupportFragmentManager() will return the FragmentManager for interacting with fragments associated with this activity. Then 2 fragments are added to the adapter for each of the title MANAGE BAR SHELF and MY BAR SHELF CART.

     class ViewPagerAdapter extends FragmentPagerAdapter {
        private final List<Fragment> mFragmentList = new ArrayList<>();
        private final List<String> mFragmentTitleList = new ArrayList<>();

        public ViewPagerAdapter(FragmentManager manager) {
            super(manager);
        }

        @Override
        public Fragment getItem(int position) {
            return mFragmentList.get(position);
        }

        @Override
        public int getCount() {
            return mFragmentList.size();
        }

        public void addFragment(Fragment fragment, String title) {
            mFragmentList.add(fragment);
            mFragmentTitleList.add(title);
           }

Then 2 new arrays are created mFragmentList and mFragmentTitleList. mFragmentList is of the type fragment and mFragmentTitleList is of the type string. On calling getItem it will return the position from mFragmentList and on calling getCount it will return the size of mFragmentList. addFragment will then add the fragment and title to respective arrays.

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        
        getMenuInflater().inflate(R.menu.bartendar_menu, menu);
        return true;
    }

Here menu is inflated. This adds items to the action bar if it is present.

