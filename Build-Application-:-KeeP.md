**Building the App**

After building login / signin / signup / register page the next step is building the dashboard feed page.

**New Dashboard App**

First step is creating a new application and call it something as dashboard, keep or accounts etc.

python manage.py startapp dashboard

Add it to settings.py:


*      INSTALLED_APPS = [
*     "django.contrib.admin",
*     "django.contrib.auth",
*     "django.contrib.contenttypes",
*     "django.contrib.sessions",
*     "django.contrib.messages",
*     "django.contrib.staticfiles",
*     **"dashboard",** #new
*      ]

Then for creating profiles in the application create Profile class in models.py

Create the follow & followed by features to Profile.

![image](https://user-images.githubusercontent.com/28626390/205899222-b4b6f7ac-d5bf-4091-894a-bb0d16b1ba44.png)

In the dashboard page we should add the "Post" Area with at least 3 features: Post, Link and Category of images.

Create a Post class in models by including the 3 features : Post body , link and category.


Do not forget to migrate to database:


* $ python manage.py makemigrations
* $ python manage.py migrate

![image](https://user-images.githubusercontent.com/28626390/205900954-1fa55c02-5491-4b5a-86f9-d7f3b9a71620.png)

***

**Create Profile**

Show each post with features in Profile and Dashboard pages

![image](https://user-images.githubusercontent.com/28626390/205901068-7da826d1-c86d-44bf-b1fd-90905e9f27d6.png)

**Build HTML**

Connect home page, login, dashboard , profile and friends pages in html.

### PAGES

**Dashboard Page**

![image](https://user-images.githubusercontent.com/28626390/205901457-47096206-4ffd-43ae-92d4-2f357a8f78df.png)

**Home Page**

![image](https://user-images.githubusercontent.com/28626390/205902182-7fa3c840-ff9f-4e49-928a-2dc96c67b0ae.png)

**Login Page**

![image](https://user-images.githubusercontent.com/28626390/205902245-42b105d0-b84d-433f-972b-4d480eff2229.png)

**Reset Password Page**

![image](https://user-images.githubusercontent.com/28626390/205902288-5b93a009-868a-4873-bea7-9475074c5152.png)

**Signup Page**


![image](https://user-images.githubusercontent.com/28626390/205902354-5610c830-81c0-41d1-99d3-cb1d69e1863d.png)

**Friends Page**

![image](https://user-images.githubusercontent.com/28626390/205902428-58dc92fa-e317-4961-89f7-6cb1da75a8f7.png)

**Profiles Page**

![image](https://user-images.githubusercontent.com/28626390/205902696-306e7a1c-5baf-446b-9973-1215498e28f9.png)
























