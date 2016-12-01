Welcome to the TypeIO Project Wiki! 

Collaborators: Parvathy Menon (parvathy-menon), Vijay Dhanota (vjdhanota), Grant Haack (snip3r95), and Ajay Curam (werein101/curamaj). 

# System Requirements
To run TypeIO, you must install minimum versions of Rails 4.2.2 and Ruby 1.9.3, although Ruby 2.0+ is preferred. 

# Installation/Running Application
Download the repository to the file directory of your choice, and unzip the contents. In a Terminal (Bash) window, navigate to the "type" directory in the folder.

    cd type

Once in the type directory, run the following command:

    rails server

This will start a server connection on your machine. Open a blank page in your browser, and in the address bar, type: 

    localhost:3000

This will open up the TypeIO Web Application. If any gems are missing, use Ctrl+C to close the server connection and run the following command in your Terminal window:

    bundle install

If any migrations are pending, you may have to run the following command before restarting your server:

    rake db:migrate 

Some machines such as versions of MacOS may require the following command when running migrations: 

    bundle exec rake db:migrate





