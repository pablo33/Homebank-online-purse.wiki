# Welcome to the Homebank-online-purse wiki!

Hi, this is a django app to manage your HomeBank wallet/purse expenses.  

I write it for me and my wife after trying several ways to annotate our expenses and store them at HomeBank app.  

You can read more about HomeBank app here: [http://homebank.free.fr/en/index.php](http://homebank.free.fr/en/index.php)

## Filosophy
Write down, anywhere, easy and fast, your daily expenses and export them periodically to your HomeBank account via CSV.  

That's it.  

## Features
Multiuser.  
Self service user management.  
Multi purses/accounts.  
Coloured purses.  
Shows your purse/account balance.  
Adds an image to the expense.  
Shows/hide exported expenses.  
Activate/deactivate purses.  
Export to CSV.  
Multilingual ready. (English defatult, spanish)  

## Deploy your own service or try my home-server.
Yes, you need a running Django service or setup one and deploy this app.

Not used to django? You are welcome to test/use my home server. Of course there is no guarantee, I'll have it running as long as I use it. I do manual backups of the database once a month.  

Try it at [http://proyectos33.ddns.net:8000/purse/](http://proyectos33.ddns.net:8000/purse/) 

## How it Works
Once logged in, you are shown your purses or your expenses page to start annotating.  

You can close the purse, activate or deactivate them. In most of cases you will be automatically redirected to your expenses page if you only have one active purse.  

You can add more than one purse.  

Annotate your expenses, they are always negative (expenses), but remember checking the box if it is an incoming or positive transaction, otherwise amounts are always negative.  
Did you fail your annotation? you can modify it, until it is exported.  

Want to have a look to your exported expenses? Activate "showing exported expenses"  

Images are always resized to a width of 800px.  

You are done and want to export data to your HomeBank account?  
Export your expenses to a CSV file when you are ready. Exporting a CSV file marks expenses as exported and you will not be able to modify or delete them later.  

I'll implement some kind of retention policy to delete old transactions and images. So it makes no sense to store images and expenses forever.  

Remember, this app just make your expenses annotations become easier to export them to your HomeBank app.  