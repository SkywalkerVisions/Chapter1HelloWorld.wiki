# **I. Purpose**
Root Cellar helps home cooks, homesteaders, and bulk shoppers reduce food waste and save money by tracking freezer meals and pantry items, alerting to expiration reminders, and generating low stock items into grocery lists. 

# **Personal Context**
I often forget what’s in my freezer/pantry; I want gentle expiry alerts and simple carb info to make home cooking easier. As someone with Type 1 diabetes, I need carb counts and reminders with these food items to make home cooking and managing my illness with ease. 

# **II. Target Users**
-Busy parents/ students: batch-cook, freeze half, forget later, so needing reminders before expiry date. 
-Homesteaders/ preppers: track preserved foods (canned, dehydrated, dry goods stock) with storage locations
-T1D: view the nutrition of your home-cooked meals along with the expiry dates 

# **III. Android Concepts**

Activities
-MainActivity: meals list
-AddMealActivity: add/edit meal(returns result to main list)
-MealDetailActivity: fragments

Fragments
-IngredientsFrament: ingredient list
-NutritionFragment: carbs & nutrition

Intents
-Explicit intents to navigate
-startActivityForResult from Main; returns new/edited meal
-Share intent from Detail (send meal info)

Styles & Themes
-Custom color palette

Dialog
-Progress dialog/UI on save, and a confirmation dialog

Notifications
-Status-bar notification "# days before expiresOn" 

Intent Filters
-view action to open a specific meal

Lifecycle
-capture Logcat screenshots

# **IV. Data Model**
Entities
1. Meal:
id, name, storageType (Freezer, Pantry, Cellar), cookedOn, expiresOn, ingredients, carbsG, notes, qty
2. InventoryItem: id, name, location ( Freezer, Pantry, Cellar), qty, reorderAt, expiresOn

Expiration logic
1. expiresSoon = expiresOn - today <= thresholdDays; schedule notification

# **V.UX Design**
1. Brand: RootCellar- Track what you store

2. Labels/ Tabs:
-FreezeFrame: Freezer meals
-PantryPal: groceries
-HarvestKeepter: gardening/canning
-ShelfLife: alerts
-PrepMate: lists

3. Palette: 
-Primary: Leaf #4CAF50
-Secondary: Earth #8D6E63
-Surface: #FAFAFA
-Dark: #121212
-Info: #009688
-Error: #D32F2F

4. Font: 
-Material/Roboto: Titles 24, Body 14
-Components: Card list for meals; Tabs for fragments

# **VI.Tech Stack & Tools**
-Android Studio, Java, Gradle
-Emulator: Pixel 7 
-GitHub (repo, readme, Wiki)
-CI: GitHub

**# VII. DevOps**
-Android Studio or SDK Manager
-Logcat showing Activity/ Fragment lifecycles
-Add meal progress dialog/UI
-Detail screen with Ingredient/Nutrition tabs
-Status bar notification preview

# **VIII. Demo Evidence**

# **VIIII.Timeline**
1. Week 2: Repo, README v1, stub Activites/Fragments
2. Week 3: code to GitHub, implement meals list, add results, theme, lifecycle
3. Week 4: Detail screen + fragments; dialogs (confirm/progress); share intent
4. Week 5: Notifications (expiration date), accessibility 
5. Week 6: README screenshots
6. Week 7: add tests; finalize documents & post to Wiki
7. Week 8: Final demo build & submit

X.Submission 
- Downloadable copy of README + link to README
- Wiki link with outline and tutorial
- GitHub Introduction lab 


References
- Google. (n.d.). *Continuous integration*.  
- Moreira, L. (2020). *3 CI options for Android projects*.  
- Codemagic. (2021). *What is CI and how to set up your CI pipeline*.  
- Farheen, S. (2016). *Android application development: Things to consider*.  
- TechBeacon. (n.d.). *5 steps to building a cloud-ready application architecture*.


 