Welcome to the camp-app wiki!

This app is a version adjusted to special event - the static and the django cms part. The camper part is possible to reuse ideationally (not implemented yet as reusable app).

# Initial configuration

In order to work the registration properly it is needed to create one within registration model.

![image](https://user-images.githubusercontent.com/15068798/160256856-03fe21ae-dee1-4b34-ae37-93a26c073280.png)

![image](https://user-images.githubusercontent.com/15068798/160256872-c75b16fd-8f85-46fb-9acc-850fc19fcbfa.png)

Regarding the `label`, contact the administrator, so that it is set to ENV variable as well, as the current webpage counts only with one valid registration at a time.

# Tricks
Once logged in as staff or superadmin - django cms toolbar appears instead of the webpage menu. 
- If you want to adjust content press Edit and then - keyboard spacebar or the very right icon and start editing details in [Content-adjustment](https://github.com/anton-pytel/camp-app/wiki/Content-adjustment) page.
![image](https://user-images.githubusercontent.com/15068798/160258021-a9b885d4-730a-4d40-bd02-627f30d6c910.png)

- if you want to use app's menu then use disable toolbar functionality.
![image](https://user-images.githubusercontent.com/15068798/160257945-aeb0ec56-35dc-4cb8-acf6-7a2482f4c9a2.png)
- In case you want to have the toolbar back log out - log in and it is back.
