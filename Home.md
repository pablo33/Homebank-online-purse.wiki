# Welcome to the Homebank-online-purse wiki!

Hi, this is a django app to manage your HomeBank wallet/purse expenses.  

I write it for me and my wife after trying several ways to annotate our expenses and store them at HomeBank app.  

You can read more about HomeBank app here: [http://homebank.free.fr/en/index.php](http://homebank.free.fr/en/index.php)

## Filosophy
Write down, easy and fast, your daily expenses and export them periodically to your HomeBank account via CSV.  

That's it.  

## Features
Multiuser.  
Self service user management.  
Multi purses/accounts.  
Multicoloured purses.  
Shows your purse/account balance.  
Adds an image to the expense.  
Shows/hide exported expenses.  
Active/deactivate purses.  
Export to CSV.  

## Deploy your own service
Yes, you have to have a running Django service or setup one.  

Not used to django? You are welcome to test/use my home server. Of course there is no guarantee, but may think that I am the first interested in having it running.

Try it at http://proyectos33.ddns.net:8000/purse/ 

## How it Works
Once logged in, you are shown your purses or your expenses page to start annotating.  

You can close the purse, activate or deactivate them. In most of cases you will be automatically redirected to your expenses page if you only have one active purse.  

You can add more than one purse.  

Annotate your expenses, check the box if it is an incoming or positive transaction, otherwise amounts are always negative.  

Images are always resized to a width of 800px.  

Export your expenses to a CSV file when you are ready. Exporting a CSV file marks expenses as exported and you will not be able to modify or delete them later.  

I'll implement some kind of retention policy to delete old transactions an images.  

Remember, this app just make your expenses annotations become easier.  