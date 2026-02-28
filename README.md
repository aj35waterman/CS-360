# CS-360
This app was built to be a simple and easy-to-use weight tracking app. The main goal was to let users log their daily weight, view their history, set a goal weight, and optionally turn on SMS notifications. 
The biggest user need I focused on was simplicity. I didn’t want to overload it with features. The login system uses SharedPreferences to store and check user credentials , which keeps it basic but functional.
The app includes a login screen, a dashboard that shows weight history, a screen to add or edit weights, and a screen to set a goal weight and handle SMS permissions. The DashboardActivity loads saved weights 
from a SQLite database and displays them in a ListView using a custom adapter. The weightDetails screen allows users to add, edit, or delete entries. I kept the UI clean and straightforward so users can quickly 
log weight without confusion. Each screen has one main purpose, which makes navigation simple and user-centered.
When coding the app, I broke everything into sections. The DashboardHelper class handles all database operations like creating the table, inserting weights, and updating records. The Weight class holds the data 
in memory. Separating these responsibilities made the project more organized and easier to debug. This is something I will continue doing in future projects because it keeps code readable and structured.
I tested the app as I built each feature. I tested login validation, adding and updating weights, deleting entries, and refreshing the dashboard when returning to it. I also tested SMS permission handling to make 
sure the app worked whether permission was granted or denied. Testing throughout the process helped me catch issues early and fix them before moving on.
I think I was most successful in how I handled the database and connected it to the UI. The SQLite database, adapter, and dashboard work together smoothly, which shows my understanding of data persistence and user interface integration. This project helped me move from just coding randomly to building something structured, functional, and user-focused.
