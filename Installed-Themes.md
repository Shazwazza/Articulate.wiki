Articulate is installed with 5 themes, each of which has a different level of functionality. It is easy to add functionality to a theme as most of the functionality is exposed by simple markup methods. Each theme, apart from Shazwazza was imported into Articulate from various MIT licensed [Ghost](http://ghost.org) themes - it is very easy to migrate a Ghost theme to Articulate.

### Shazwazza

This theme is the one I've been using for my own blog http://shazwazza.com for years, it was originally modified from a BlogEngine.net theme. It has been updated with new styles & fonts and is now responsive (based on [ResponsiveBp](http://responsivebp.com/)). 

*__This theme contains the most features of all other themes shipped with Articulate.__*

##### Required modifications

This theme supports the Twitter 'Follow' button, if you want this functionality you'll need to modify the partial view: /App_Plugins/Articulate/Themes/Shazwazza/Views/Partials/Follow.cshtml and follow the instructions listed in that file to enter your own Twitter name.

### VAPOR

This is the default theme installed, it is a very clean & simple responsive theme but supports more functionality of any of the other imported Ghost themes. Originally created by [Seth Lilly](http://www.sethlilly.com/open-source/vapor/)

### Phantom

Original theme for Ghost can be found here: [https://github.com/Bartinger/phantom/](https://github.com/Bartinger/phantom/). It's a nice simple responsive theme.

##### Required modifications

This theme has profile buttons on the sidebar featuring Twitter, Google+ and GitHub accounts. If you want this functionality you'll need to modify the partial view: /App_Plugins/Articulate/Themes/Phantom/Views/Partials/Sidebar.cshtml and follow the instructions listed in that file to enter your own account aliases.

### Mini

The original author's site can be found here: [http://www.thyu.org/www/](http://www.thyu.org/www/) but unfortunately their demo site for the Ghost theme is down. The theme's repository is here [https://github.com/thyu/minighost](https://github.com/thyu/minighost). This theme supports approx the same amount of features as 'Phantom' as is responsive.

### Edictum

The author's sites can be found here: [http://ivanbarcia.eu/edictum.php](http://ivanbarcia.eu/edictum.php), 
This is the simplest theme and is catered more towards editorial content. It is also responsive.